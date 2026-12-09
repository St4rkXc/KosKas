/**
 * @module App.vue
 * @description Root component for KosKas. Orchestrates the entire application UI:
 * - Auth gate (login screen vs. authenticated app)
 * - Three views: Dashboard (pockets overview), History (transaction list), Performance (monthly analytics)
 * - Modal management for KeypadModal, PocketSettingsModal, TransferModal
 * - Status banners for storage/sync failures
 * - Computed properties for pocket stats, daily Pangan targets, monthly performance comparison
 * - Month navigation for the Performance view with archive lookup
 */
<script setup lang="ts">
import { ref, computed, onMounted } from "vue";
import {
    Settings,
    RefreshCw,
    Trash2,
    Plus,
    ArrowLeftRight,
    BarChart3,
    LayoutGrid,
    TrendingUp,
    TrendingDown,
    ChevronLeft,
    ChevronRight,
    Clock,
    LogOut,
    Wallet,
    Sparkles,
    ArrowUpRight,
    ShoppingBag,
    PiggyBank,
} from "lucide-vue-next";
import KeypadModal from "./components/KeypadModal.vue";
import PocketSettingsModal from "./components/PocketSettingsModal.vue";
import TransferModal from "./components/TransferModal.vue";
import KosKasLogo from "./components/KosKasLogo.vue";
import { useStore } from "./store";
import { formatRupiah, vibrate, hexFromColorClass, POCKET_IDS } from "./types";
import { resolveIcon } from "./iconMap";
import { useAuth } from "./composables/useAuth";

const store = useStore();
const { user: authUser, loading: authLoading, signIn, signUp, signInWithGoogle, signOut } = useAuth();
const showHistory = ref(false);
const showPerformance = ref(false);
const showAllocation = ref(false);
const isKeypadOpen = ref(false);
const selectedKeypadPocketId = ref<string | undefined>(undefined);
const isTransferOpen = ref(false);
const pocketFilter = ref<"all" | "spending" | "saving">("all");

const selectedMonth = ref(new Date());
const email = ref("");
const password = ref("");
const authError = ref("");
const isSignUp = ref(false);

const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

async function handleAuth() {
    authError.value = "";
    const trimmedEmail = email.value.trim();
    if (!emailRegex.test(trimmedEmail)) {
        authError.value = "Please enter a valid email address.";
        return;
    }
    try {
        if (isSignUp.value) {
            await signUp(trimmedEmail, password.value);
        } else {
            await signIn(trimmedEmail, password.value);
        }
    } catch (e: any) {
        const msg = e?.message || "Authentication failed";
        if (msg.includes("Invalid login credentials")) {
            authError.value = "Invalid email or password.";
        } else if (msg.includes("User already registered")) {
            authError.value = "An account with this email already exists.";
        } else if (msg.includes("Email not confirmed")) {
            authError.value = "Please confirm your email address before signing in.";
        } else {
            authError.value = "An unexpected error occurred. Please try again.";
            console.error("Auth error:", e);
        }
    }
}

async function handleGoogleAuth() {
    authError.value = "";
    try {
        await signInWithGoogle();
    } catch (e: any) {
        authError.value = e?.message || "Google sign-in failed.";
    }
}

const pocketMap = computed(() => {
    const map: Record<string, (typeof store.pockets)[number] & { hexColor: string }> = {};
    for (const p of store.pockets) {
        map[p.id] = { ...p, hexColor: hexFromColorClass(p.colorClass) };
    }
    return map;
});

const getPocket = (id: string | undefined) => (id ? pocketMap.value[id] : undefined);

onMounted(() => {
    store.loadFromStorage();
});

const daysRemaining = computed(() => {
    const now = new Date();
    const daysInMonth = new Date(now.getFullYear(), now.getMonth() + 1, 0).getDate();
    return daysInMonth - now.getDate() + 1;
});

const pocketStats = computed(() => {
    const spent: Record<string, number> = {};
    for (const p of store.pockets) spent[p.id] = 0;

    for (const t of store.currentMonthTransactions) {
        if (t.type === "expense" && t.fromPocketId && t.fromPocketId in spent) {
            spent[t.fromPocketId] += t.amount;
        }
    }

    const stats: Record<string, { spent: number; remaining: number; percentage: number; isOver: boolean }> = {};
    for (const pocket of store.pockets) {
        const s = spent[pocket.id];
        const remaining = store.pocketBalances[pocket.id] || 0;
        stats[pocket.id] = {
            spent: s,
            remaining,
            percentage: pocket.allocation > 0 ? Math.min((s / pocket.allocation) * 100, 100) : 0,
            isOver: remaining < 0,
        };
    }
    return stats;
});

const remainingPercentage = computed(() => {
    if (store.totalAllocation <= 0) return 0;
    return Math.max(0, Math.min(100, Math.round((store.totalRemaining / store.totalAllocation) * 100)));
});

const ringDashOffset = computed(() => {
    const circumference = 251.2;
    return circumference - (remainingPercentage.value / 100) * circumference;
});

const filteredPockets = computed(() => {
    if (pocketFilter.value === "all") return store.pockets;
    if (pocketFilter.value === "saving") {
        return store.pockets.filter((p) => p.id === POCKET_IDS.SAVING || p.id === POCKET_IDS.LEFTOVER);
    }
    return store.pockets.filter((p) => p.id !== POCKET_IDS.SAVING && p.id !== POCKET_IDS.LEFTOVER);
});

const recentTransactions = computed(() => store.transactions.slice(0, 3));

function getPocketCardTone(index: number) {
    const tones = [
        "bg-lavender-soft text-on-lavender-soft hover:bg-lavender/60",
        "bg-peach text-on-peach hover:opacity-90",
        "bg-surface-container-lowest text-on-surface hover:bg-surface-container-low",
    ];
    return tones[index % tones.length];
}

function getFilledSegments(pocketId: string, allocation: number): number {
    if (allocation <= 0) return 0;
    const remaining = store.pocketBalances[pocketId] || 0;
    const ratio = Math.max(0, Math.min(1, remaining / allocation));
    return Math.round(ratio * 5);
}

const monthlyPerformance = computed(() => {
    const txs = selectedMonthTransactions.value;
    const prevTxs = previousMonthTransactions.value;

    const spentMap: Record<string, number> = {};
    const prevSpentMap: Record<string, number> = {};
    const countMap: Record<string, number> = {};
    const prevCountMap: Record<string, number> = {};

    for (const p of store.pockets) {
        spentMap[p.id] = 0;
        prevSpentMap[p.id] = 0;
        countMap[p.id] = 0;
        prevCountMap[p.id] = 0;
    }

    for (const t of txs) {
        if (t.type === "expense" && t.fromPocketId && t.fromPocketId in spentMap) {
            spentMap[t.fromPocketId] += t.amount;
            countMap[t.fromPocketId]++;
        }
    }
    for (const t of prevTxs) {
        if (t.type === "expense" && t.fromPocketId && t.fromPocketId in prevSpentMap) {
            prevSpentMap[t.fromPocketId] += t.amount;
            prevCountMap[t.fromPocketId]++;
        }
    }

    const performance = store.pockets.map((pocket) => {
        const spent = spentMap[pocket.id];
        const transactionCount = countMap[pocket.id];
        const remaining = pocket.allocation - spent;
        const utilization = pocket.allocation > 0 ? (spent / pocket.allocation) * 100 : 0;
        const isOver = remaining < 0;

        const prevSpent = prevSpentMap[pocket.id];
        const spendingChange = prevSpent > 0 ? ((spent - prevSpent) / prevSpent) * 100 : spent > 0 ? 100 : 0;
        const isBoros = spent > prevSpent;

        return {
            id: pocket.id,
            name: pocket.name,
            icon: pocket.icon,
            colorClass: pocket.colorClass,
            allocation: pocket.allocation,
            spent,
            prevSpent,
            remaining,
            utilization,
            isOver,
            transactionCount,
            spendingChange: Math.abs(spendingChange),
            isBoros,
        };
    });

    performance.sort((a, b) => b.utilization - a.utilization);

    const totalSpent = performance.reduce((sum, p) => sum + p.spent, 0);
    const totalAllocation = performance.reduce((sum, p) => sum + p.allocation, 0);
    const overallUtilization = totalAllocation > 0 ? (totalSpent / totalAllocation) * 100 : 0;
    const mostUsedPocket = performance[0] || null;
    const leastUsedPocket = performance[performance.length - 1] || null;

    const prevTotalSpent = performance.reduce((sum, p) => sum + p.prevSpent, 0);
    const totalSpendingChange = prevTotalSpent > 0 ? ((totalSpent - prevTotalSpent) / prevTotalSpent) * 100 : totalSpent > 0 ? 100 : 0;
    const isOverallBoros = totalSpent > prevTotalSpent;

    return {
        pockets: performance,
        totalSpent,
        prevTotalSpent,
        totalAllocation,
        overallUtilization,
        mostUsedPocket,
        leastUsedPocket,
        totalSpendingChange: Math.abs(totalSpendingChange),
        isOverallBoros,
    };
});

const dailyPanganStats = computed(() => {
    const panganPocket = store.pockets.find((p) => p.id === POCKET_IDS.PANGAN);
    const panganAllocation = panganPocket ? panganPocket.allocation : 1500000;

    const now = new Date();
    const daysInMonth = new Date(now.getFullYear(), now.getMonth() + 1, 0).getDate();

    const dailyTarget = Math.floor(panganAllocation / daysInMonth);

    const todayStart = new Date(now.getFullYear(), now.getMonth(), now.getDate()).getTime();
    let spentToday = 0;
    for (const t of store.transactions) {
        if (t.type === "expense" && t.fromPocketId === POCKET_IDS.PANGAN && t.timestamp >= todayStart) {
            spentToday += t.amount;
        }
    }

    return {
        dailyTarget,
        remainingToday: dailyTarget - spentToday,
        spentToday,
    };
});

function handleAddExpense(pocketId: string, amount: number) {
    store.addExpense(pocketId, amount);
}

function handleReset() {
    if (window.confirm("Yakin ingin reset bulan ini? Semua data pengeluaran dan transfer akan hilang.")) {
        store.resetMonth();
    }
}

function removeTransaction(id: string) {
    vibrate([20, 20]);
    store.removeTransaction(id);
}

const currentDateStr = computed(() => {
    const days = ["Minggu", "Senin", "Selasa", "Rabu", "Kamis", "Jumat", "Sabtu"];
    const months = ["Jan", "Feb", "Mar", "Apr", "Mei", "Jun", "Jul", "Agu", "Sep", "Okt", "Nov", "Des"];
    const now = new Date();
    return `${days[now.getDay()]}, ${now.getDate()} ${months[now.getMonth()]} ${now.getFullYear()}`;
});

function getMonthStart(date: Date): number {
    return new Date(date.getFullYear(), date.getMonth(), 1).getTime();
}

function getMonthEnd(date: Date): number {
    return new Date(date.getFullYear(), date.getMonth() + 1, 0, 23, 59, 59, 999).getTime();
}

function getTransactionsForMonth(date: Date) {
    if (isCurrentMonth(date)) {
        return store.currentMonthTransactions;
    }
    const start = getMonthStart(date);
    const end = getMonthEnd(date);
    return store.transactions.filter((t) => t.timestamp >= start && t.timestamp <= end);
}

function getPreviousMonth(date: Date): Date {
    return new Date(date.getFullYear(), date.getMonth() - 1, 1);
}

function getNextMonth(date: Date): Date {
    return new Date(date.getFullYear(), date.getMonth() + 1, 1);
}

function isCurrentMonth(date: Date): boolean {
    const now = new Date();
    return date.getMonth() === now.getMonth() && date.getFullYear() === now.getFullYear();
}

const selectedMonthName = computed(() => {
    const months = ["Januari", "Februari", "Maret", "April", "Mei", "Juni", "Juli", "Agustus", "September", "Oktober", "November", "Desember"];
    return `${months[selectedMonth.value.getMonth()]} ${selectedMonth.value.getFullYear()}`;
});

const selectedMonthTransactions = computed(() => getTransactionsForMonth(selectedMonth.value));

const previousMonthTransactions = computed(() => getTransactionsForMonth(getPreviousMonth(selectedMonth.value)));

const nowDate = computed(() => new Date());

function formatDateTime(timestamp: number) {
    const date = new Date(timestamp);
    const now = nowDate.value;

    const isToday = date.getDate() === now.getDate() && date.getMonth() === now.getMonth() && date.getFullYear() === now.getFullYear();

    const yesterday = new Date(now);
    yesterday.setDate(now.getDate() - 1);
    const isYesterday =
        date.getDate() === yesterday.getDate() && date.getMonth() === yesterday.getMonth() && date.getFullYear() === yesterday.getFullYear();

    const timeStr = `${date.getHours().toString().padStart(2, "0")}:${date.getMinutes().toString().padStart(2, "0")}`;

    if (isToday) {
        return `Hari ini, ${timeStr}`;
    } else if (isYesterday) {
        return `Kemarin, ${timeStr}`;
    } else {
        const monthsShort = ["Jan", "Feb", "Mar", "Apr", "Mei", "Jun", "Jul", "Agu", "Sep", "Okt", "Nov", "Des"];
        return `${date.getDate()} ${monthsShort[date.getMonth()]}, ${timeStr}`;
    }
}

function openKeypad(pocketId?: string) {
    selectedKeypadPocketId.value = pocketId;
    isKeypadOpen.value = true;
}

function openDashboard() {
    showHistory.value = false;
    showPerformance.value = false;
    showAllocation.value = false;
}

function openHistory() {
    showHistory.value = true;
    showPerformance.value = false;
    showAllocation.value = false;
}

function openPerformance() {
    showPerformance.value = true;
    showHistory.value = false;
    showAllocation.value = false;
}

function openAllocation() {
    showAllocation.value = true;
    showHistory.value = false;
    showPerformance.value = false;
}
</script>

<template>
    <div v-if="authLoading" class="min-h-screen bg-surface text-on-surface"></div>

    <!-- Auth Gate -->
    <div v-else-if="!authUser" class="min-h-screen bg-surface flex items-center justify-center p-5 select-none">
        <div class="bg-surface-container-lowest border border-outline-variant p-8 rounded-[24px] w-full max-w-sm space-y-6">
            <div class="text-center space-y-2">
                <div class="flex justify-center">
                    <KosKasLogo :size="48" />
                </div>
                <h1 class="font-headline text-[28px] font-bold text-on-surface">KosKas</h1>
                <p class="text-on-surface-variant text-sm">Sign in to sync your pockets</p>
            </div>

            <div class="space-y-3">
                <input
                    v-model="email"
                    type="email"
                    placeholder="Email"
                    autocomplete="email"
                    class="w-full bg-surface-container border border-outline-variant rounded-[12px] px-4 py-3 text-on-surface placeholder:text-on-surface-variant focus:outline-none focus:border-coral transition-colors"
                />
                <input
                    v-model="password"
                    type="password"
                    placeholder="Password"
                    :autocomplete="isSignUp ? 'new-password' : 'current-password'"
                    class="w-full bg-surface-container border border-outline-variant rounded-[12px] px-4 py-3 text-on-surface placeholder:text-on-surface-variant focus:outline-none focus:border-coral transition-colors"
                    @keyup.enter="handleAuth"
                />
                <p v-if="authError" class="text-neon-danger text-xs">{{ authError }}</p>
            </div>

            <div class="flex gap-2">
                <button
                    @click="
                        isSignUp = false;
                        handleAuth();
                    "
                    :class="[
                        'flex-1 py-3 rounded-full font-semibold text-sm transition-colors',
                        isSignUp ? 'bg-surface-container text-on-surface-variant' : 'bg-coral text-on-coral hover:opacity-90',
                    ]"
                >
                    Sign In
                </button>
                <button
                    @click="
                        isSignUp = true;
                        handleAuth();
                    "
                    :class="[
                        'flex-1 py-3 rounded-full font-semibold text-sm transition-colors',
                        isSignUp ? 'bg-coral text-on-coral hover:opacity-90' : 'bg-surface-container text-on-surface hover:bg-surface-container-high',
                    ]"
                >
                    Sign Up
                </button>
            </div>

            <div class="relative">
                <div class="absolute inset-0 flex items-center">
                    <div class="w-full border-t border-outline-variant"></div>
                </div>
                <div class="relative flex justify-center text-xs">
                    <span class="bg-surface-container-lowest px-3 text-on-surface-variant">or</span>
                </div>
            </div>

            <button
                @click="handleGoogleAuth"
                class="w-full flex items-center justify-center gap-3 bg-surface-container border border-outline-variant text-on-surface py-3 rounded-full font-semibold text-sm hover:bg-surface-container-high transition-colors"
            >
                <svg class="w-5 h-5" viewBox="0 0 24 24">
                    <path fill="#4285F4" d="M22.56 12.25c0-.78-.07-1.53-.2-2.25H12v4.26h5.92c-.26 1.37-1.04 2.53-2.21 3.31v2.77h3.57c2.08-1.92 3.28-4.74 3.28-8.09z" />
                    <path fill="#34A853" d="M12 23c2.97 0 5.46-.98 7.28-2.66l-3.57-2.77c-.98.66-2.23 1.06-3.71 1.06-2.86 0-5.29-1.93-6.16-4.53H2.18v2.84C3.99 20.53 7.7 23 12 23z" />
                    <path fill="#FBBC05" d="M5.84 14.09c-.22-.66-.35-1.36-.35-2.09s.13-1.43.35-2.09V7.07H2.18C1.43 8.55 1 10.22 1 12s.43 3.45 1.18 4.93l2.85-2.22.81-.62z" />
                    <path fill="#EA4335" d="M12 5.38c1.62 0 3.06.56 4.21 1.64l3.15-3.15C17.45 2.09 14.97 1 12 1 7.7 1 3.99 3.47 2.18 7.07l3.66 2.84c.87-2.6 3.3-4.53 6.16-4.53z" />
                </svg>
                Continue with Google
            </button>
        </div>
    </div>

    <!-- Sync Error State -->
    <div v-else-if="!store.isLoaded && store.syncFailed" class="min-h-screen bg-surface text-on-surface flex items-center justify-center">
        <div class="text-center max-w-md px-6">
            <div class="text-5xl mb-4">⚠️</div>
            <h2 class="text-on-surface text-xl font-headline font-bold mb-2">Failed to load data</h2>
            <p class="text-on-surface-variant mb-6 text-sm">Could not connect to Supabase. Please check your internet connection and try again.</p>
            <button @click="location.reload()" class="px-6 py-3 bg-coral text-on-coral font-semibold rounded-full hover:opacity-90 transition-opacity">
                Retry
            </button>
        </div>
    </div>

    <!-- Loading State -->
    <div v-else-if="!store.isLoaded" class="min-h-screen bg-surface text-on-surface flex items-center justify-center">
        <div class="text-center">
            <div class="animate-spin rounded-full h-10 w-10 border-b-2 border-coral mx-auto"></div>
            <p class="mt-4 text-on-surface-variant font-mono text-sm">Loading your pockets...</p>
        </div>
    </div>

    <!-- Main App Shell (Klip Dark-Mode Mobile-First Container) -->
    <div v-else class="min-h-screen bg-surface text-on-surface font-body antialiased select-none">
        <div v-if="store.syncFailed" class="fixed top-0 left-0 right-0 z-50 bg-neon-danger/20 border-b border-neon-danger px-4 py-2 text-center backdrop-blur-sm">
            <span class="text-neon-danger text-xs font-mono">⚠ Supabase sync failed — please check your internet connection</span>
        </div>

        <div class="min-h-screen max-w-md mx-auto bg-surface flex flex-col relative">
            <!-- Top Header -->
            <header class="px-5 pt-6 pb-4 flex items-center justify-between gap-4">
                <div class="flex flex-col gap-1">
                    <div class="flex items-center gap-2">
                        <span class="text-[11px] font-semibold uppercase tracking-[0.4px] text-on-surface-variant">
                            {{ currentDateStr }}
                        </span>
                        <span class="font-mono text-[10px] text-on-surface-variant">
                            •
                            <span v-if="store.isSyncing" class="text-coral animate-pulse">SYNC: SYNCING...</span>
                            <span v-else-if="store.syncFailed" class="text-neon-danger">SYNC: FAILED</span>
                            <span v-else class="text-success">SYNC: OK</span>
                        </span>
                    </div>
                    <button @click="openDashboard" class="flex items-center gap-3 text-left group">
                        <KosKasLogo :size="36" class="shadow-[0_4px_14px_rgba(16,185,129,0.18)] rounded-[9px] group-hover:scale-95 transition-transform" />
                        <h1 class="font-headline text-[28px] leading-8 font-bold tracking-[-0.5px] text-on-surface">
                            KosKas
                        </h1>
                    </button>
                </div>

                <div class="flex items-center gap-2">
                    <button
                        @click="signOut"
                        aria-label="Sign Out"
                        title="Sign Out"
                        class="relative inline-flex items-center justify-center w-11 h-11 rounded-full bg-surface-container-lowest border border-outline-variant text-on-surface hover:bg-surface-container-low transition-colors"
                    >
                        <LogOut :size="18" aria-hidden="true" />
                    </button>
                </div>
            </header>

            <!-- Main Content -->
            <main class="px-5 pb-32 flex flex-col gap-6 flex-1">
                <Transition name="fade" mode="out-in">
                    <!-- VIEW 1: HISTORY / ACTIVITY -->
                    <div v-if="showHistory" class="flex flex-col gap-4">
                        <div class="flex items-center justify-between gap-2">
                            <h2 class="font-headline text-[22px] font-bold text-on-surface">Aktivitas Terakhir</h2>
                            <div class="flex items-center gap-2">
                                <button
                                    @click="handleReset"
                                    class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full bg-surface-container-lowest border border-outline-variant text-xs font-semibold text-neon-danger hover:bg-surface-container-low transition-colors"
                                >
                                    <RefreshCw :size="12" />
                                    Reset
                                </button>
                            </div>
                        </div>

                        <div v-if="store.transactions.length === 0" class="bg-surface-container-lowest rounded-[24px] p-10 text-center text-on-surface-variant font-mono text-sm">
                            Belum ada aktivitas transaksi.
                        </div>

                        <TransitionGroup v-else name="list" tag="div" class="flex flex-col gap-2">
                            <article
                                v-for="tx in store.transactions"
                                :key="tx.id"
                                class="bg-surface-container-lowest rounded-[24px] p-4 flex items-center justify-between gap-4 group relative overflow-hidden"
                            >
                                <div class="flex items-center gap-4 min-w-0">
                                    <div
                                        :class="[
                                            'w-12 h-12 rounded-[16px] flex items-center justify-center shrink-0',
                                            tx.type === 'expense' ? 'bg-peach text-on-peach' : 'bg-lavender-soft text-on-lavender-soft',
                                        ]"
                                    >
                                        <component
                                            :is="tx.type === 'expense' ? resolveIcon(getPocket(tx.fromPocketId)?.icon || 'ShoppingBag') : tx.isRollover ? PiggyBank : ArrowLeftRight"
                                            :size="18"
                                        />
                                    </div>
                                    <div class="flex flex-col gap-0.5 min-w-0">
                                        <span class="text-[11px] font-semibold uppercase tracking-[0.4px] text-on-surface-variant truncate">
                                            {{ formatDateTime(tx.timestamp) }}
                                            <template v-if="tx.type === 'expense'"> · {{ getPocket(tx.fromPocketId)?.name || "Pocket" }}</template>
                                            <template v-else-if="tx.isRollover"> · Rollover</template>
                                            <template v-else> · Transfer</template>
                                        </span>
                                        <h3 class="font-title text-[16px] font-semibold text-on-surface truncate">
                                            <span v-if="tx.type === 'expense'">
                                                {{ tx.note || getPocket(tx.fromPocketId)?.name || "Pengeluaran" }}
                                            </span>
                                            <span v-else-if="tx.isRollover">Sisa pangan harian {{ tx.rolloverDate }}</span>
                                            <span v-else>
                                                {{ getPocket(tx.fromPocketId)?.name }} → {{ getPocket(tx.toPocketId)?.name }}
                                            </span>
                                        </h3>
                                    </div>
                                </div>

                                <div class="flex items-center gap-2 shrink-0">
                                    <span
                                        :class="[
                                            'font-mono text-[15px] font-semibold tabular-nums',
                                            tx.type === 'expense' ? 'text-on-surface' : 'text-success',
                                        ]"
                                    >
                                        {{ tx.type === "expense" ? "-" : "+" }}{{ formatRupiah(tx.amount).replace("Rp", "").trim() }}
                                    </span>

                                    <button
                                        v-if="!tx.isRollover"
                                        @click="removeTransaction(tx.id)"
                                        class="w-9 h-9 rounded-full bg-surface-container flex items-center justify-center text-on-surface-variant hover:text-neon-danger hover:bg-neon-danger/10 transition-colors"
                                        :aria-label="`Hapus transaksi ${tx.id}`"
                                    >
                                        <Trash2 :size="15" />
                                    </button>
                                </div>
                            </article>
                        </TransitionGroup>
                    </div>

                    <!-- VIEW 2: PERFORMANCE / LAPORAN -->
                    <div v-else-if="showPerformance" class="flex flex-col gap-6">
                        <div class="flex items-center justify-between gap-3">
                            <div class="flex items-center gap-2">
                                <button
                                    @click="selectedMonth = getPreviousMonth(selectedMonth)"
                                    class="w-9 h-9 rounded-full bg-surface-container-lowest border border-outline-variant flex items-center justify-center text-on-surface-variant hover:text-on-surface transition-colors"
                                >
                                    <ChevronLeft :size="18" />
                                </button>
                                <div class="flex flex-col">
                                    <h2 class="font-headline text-[20px] font-bold text-on-surface leading-tight">{{ selectedMonthName }}</h2>
                                    <span class="text-[11px] uppercase tracking-[0.4px] text-on-surface-variant font-semibold">Laporan Bulanan</span>
                                </div>
                                <button
                                    @click="selectedMonth = getNextMonth(selectedMonth)"
                                    :class="[
                                        'w-9 h-9 rounded-full bg-surface-container-lowest border border-outline-variant flex items-center justify-center transition-colors',
                                        isCurrentMonth(selectedMonth) ? 'text-on-surface-variant/30 cursor-not-allowed' : 'text-on-surface-variant hover:text-on-surface',
                                    ]"
                                    :disabled="isCurrentMonth(selectedMonth)"
                                >
                                    <ChevronRight :size="18" />
                                </button>
                            </div>
                            <button
                                v-if="!isCurrentMonth(selectedMonth)"
                                @click="selectedMonth = new Date()"
                                class="px-3 py-1.5 text-xs font-semibold text-coral bg-coral/10 rounded-full hover:bg-coral/20 transition-colors"
                            >
                                Bulan Ini
                            </button>
                        </div>

                        <!-- Comparison Card -->
                        <section class="bg-lime text-on-lime rounded-[24px] p-6 flex flex-col gap-4">
                            <div class="flex items-center justify-between">
                                <div class="flex items-center gap-3">
                                    <div class="w-11 h-11 rounded-[14px] flex items-center justify-center" :class="monthlyPerformance.isOverallBoros ? 'bg-neon-danger/15' : 'bg-coral/15'">
                                        <component :is="monthlyPerformance.isOverallBoros ? TrendingUp : TrendingDown" :size="22" :class="monthlyPerformance.isOverallBoros ? 'text-neon-danger' : 'text-coral'" />
                                    </div>
                                    <div>
                                        <div class="text-xs font-semibold text-on-surface-variant">
                                            {{ monthlyPerformance.isOverallBoros ? "Lebih Boros" : "Lebih Hemat" }} dari Bulan Lalu
                                        </div>
                                        <div class="font-headline text-[28px] font-extrabold tabular-nums" :class="monthlyPerformance.isOverallBoros ? 'text-neon-danger' : 'text-success'">
                                            {{ monthlyPerformance.totalSpendingChange.toFixed(1) }}%
                                        </div>
                                    </div>
                                </div>
                            </div>
                            <div class="grid grid-cols-2 gap-3 pt-3 border-t border-outline-variant">
                                <div>
                                    <div class="text-[11px] uppercase tracking-[0.4px] text-on-surface-variant font-semibold">Total Pengeluaran</div>
                                    <div class="font-mono text-base font-bold text-on-surface tabular-nums mt-0.5">{{ formatRupiah(monthlyPerformance.totalSpent) }}</div>
                                </div>
                                <div>
                                    <div class="text-[11px] uppercase tracking-[0.4px] text-on-surface-variant font-semibold">Bulan Lalu</div>
                                    <div class="font-mono text-base font-bold text-on-surface-variant tabular-nums mt-0.5">{{ formatRupiah(monthlyPerformance.prevTotalSpent) }}</div>
                                </div>
                            </div>
                        </section>

                        <!-- 3 Stat Pills -->
                        <div class="grid grid-cols-3 gap-2">
                            <div class="bg-surface-container-lowest rounded-[20px] p-4">
                                <div class="text-[11px] font-semibold text-on-surface-variant mb-1">Alokasi</div>
                                <div class="font-mono text-sm font-bold text-on-surface tabular-nums truncate">{{ formatRupiah(monthlyPerformance.totalAllocation) }}</div>
                            </div>
                            <div class="bg-surface-container-lowest rounded-[20px] p-4">
                                <div class="text-[11px] font-semibold text-on-surface-variant mb-1">Terpakai</div>
                                <div class="font-mono text-sm font-bold tabular-nums truncate" :class="monthlyPerformance.overallUtilization > 80 ? 'text-neon-danger' : 'text-on-surface'">
                                    {{ formatRupiah(monthlyPerformance.totalSpent) }}
                                </div>
                            </div>
                            <div class="bg-surface-container-lowest rounded-[20px] p-4">
                                <div class="text-[11px] font-semibold text-on-surface-variant mb-1">Utilisasi</div>
                                <div class="font-mono text-sm font-bold tabular-nums" :class="monthlyPerformance.overallUtilization > 80 ? 'text-neon-danger' : monthlyPerformance.overallUtilization > 50 ? 'text-neon-warn' : 'text-success'">
                                    {{ monthlyPerformance.overallUtilization.toFixed(1) }}%
                                </div>
                            </div>
                        </div>

                        <!-- Per Pocket Analysis -->
                        <div class="bg-surface-container-lowest rounded-[24px] p-5 flex flex-col gap-4">
                            <div class="flex items-center justify-between">
                                <h3 class="font-headline text-[18px] font-bold text-on-surface">Analisis Per Pocket</h3>
                                <div class="flex gap-3 text-[11px] font-semibold text-on-surface-variant">
                                    <span class="flex items-center gap-1"><span class="w-2 h-2 rounded-full bg-coral"></span>Hemat</span>
                                    <span class="flex items-center gap-1"><span class="w-2 h-2 rounded-full bg-neon-danger"></span>Boros</span>
                                </div>
                            </div>

                            <div class="space-y-4">
                                <div v-for="pocket in monthlyPerformance.pockets" :key="pocket.id" class="flex flex-col gap-1.5">
                                    <div class="flex items-center justify-between">
                                        <div class="flex items-center gap-2.5">
                                            <div :class="['w-8 h-8 rounded-[10px] flex items-center justify-center shrink-0', pocket.colorClass]">
                                                <component :is="resolveIcon(pocket.icon)" :size="14" />
                                            </div>
                                            <span class="font-title text-sm font-semibold text-on-surface">{{ pocket.name }}</span>
                                        </div>
                                        <div class="flex items-center gap-2">
                                            <span v-if="pocket.prevSpent > 0" class="text-[11px] font-mono px-2 py-0.5 rounded-full" :class="pocket.isBoros ? 'bg-neon-danger/15 text-neon-danger' : 'bg-coral/15 text-success'">
                                                {{ pocket.isBoros ? "Boros" : "Hemat" }} {{ pocket.spendingChange.toFixed(0) }}%
                                            </span>
                                            <span class="text-xs font-mono text-on-surface-variant tabular-nums">{{ formatRupiah(pocket.spent) }}</span>
                                        </div>
                                    </div>
                                    <div class="h-2 bg-surface-container rounded-full overflow-hidden">
                                        <div :class="['h-full rounded-full transition-all duration-300', pocket.colorClass]" :style="{ width: `${Math.min(pocket.utilization, 100)}%` }"></div>
                                    </div>
                                    <div class="flex justify-between text-[11px] text-on-surface-variant font-mono">
                                        <span>{{ pocket.utilization.toFixed(1) }}% terpakai</span>
                                        <span>{{ pocket.transactionCount }}x transaksi</span>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- VIEW 3: ALOKASI & PENGATURAN POCKET (PAGE) -->
                    <div v-else-if="showAllocation" class="flex flex-col gap-5">
                        <PocketSettingsModal :is-open="true" :as-page="true" @close="openDashboard" />
                    </div>

                    <!-- VIEW 4: DASHBOARD / POCKETS OVERVIEW -->
                    <div v-else class="flex flex-col gap-6">
                        <!-- Hero Balance Card (Klip Card-Action) -->
                        <section aria-label="Total balance overview" class="bg-lime text-on-lime rounded-[24px] p-6 flex flex-col gap-4">
                            <div class="flex items-center justify-between gap-4">
                                <div class="flex flex-col gap-1 min-w-0">
                                    <div class="flex items-center gap-1.5 text-on-surface-variant">
                                        <Wallet :size="16" aria-hidden="true" />
                                        <span class="text-sm font-semibold">Total Sisa Saldo</span>
                                    </div>
                                    <p class="font-headline text-[30px] leading-9 font-extrabold tracking-[-0.75px] tabular-nums text-on-surface truncate">
                                        {{ formatRupiah(store.totalRemaining) }}
                                    </p>
                                    <p class="text-[13px] text-on-surface-variant font-medium">
                                        dari {{ formatRupiah(store.totalAllocation) }} alokasi
                                    </p>
                                    <div class="flex items-center gap-2 mt-1 flex-wrap">
                                        <span
                                            :class="[
                                                'px-2.5 py-0.5 rounded-full text-[11px] font-bold uppercase tracking-[0.4px]',
                                                store.totalRemaining < 0
                                                    ? 'bg-neon-danger text-white'
                                                    : store.totalRemaining < store.totalAllocation * 0.2
                                                      ? 'bg-neon-warn text-black'
                                                      : 'bg-coral text-on-coral',
                                            ]"
                                        >
                                            {{ store.totalRemaining < 0 ? "Danger" : store.totalRemaining < store.totalAllocation * 0.2 ? "Warning" : "Aman" }}
                                        </span>
                                        <span class="font-mono text-xs text-on-surface-variant">{{ daysRemaining }} Hari Menuju Reset</span>
                                    </div>
                                </div>

                                <!-- Progress Ring -->
                                <div class="relative w-24 h-24 shrink-0 flex items-center justify-center" :aria-label="`${remainingPercentage} percent remaining`">
                                    <svg class="w-24 h-24 -rotate-90" viewBox="0 0 100 100" aria-hidden="true">
                                        <circle cx="50" cy="50" r="40" fill="none" stroke="#F4F4F5" stroke-opacity="0.14" stroke-width="10"></circle>
                                        <circle
                                            cx="50"
                                            cy="50"
                                            r="40"
                                            fill="none"
                                            :stroke="store.totalRemaining < 0 ? '#EF4444' : store.totalRemaining < store.totalAllocation * 0.2 ? '#F59E0B' : '#10B981'"
                                            stroke-width="10"
                                            stroke-linecap="round"
                                            stroke-dasharray="251.2"
                                            :stroke-dashoffset="ringDashOffset"
                                            class="transition-all duration-300"
                                        ></circle>
                                    </svg>
                                    <div class="absolute inset-0 flex flex-col items-center justify-center text-center">
                                        <span class="font-headline text-[22px] font-bold tabular-nums leading-none">{{ remainingPercentage }}</span>
                                        <span class="text-[10px] font-semibold uppercase tracking-[0.4px] text-on-surface-variant">% SISA</span>
                                    </div>
                                </div>
                            </div>

                            <footer class="grid grid-cols-2 gap-2">
                                <button
                                    @click="isTransferOpen = true"
                                    type="button"
                                    class="inline-flex items-center justify-center gap-1.5 px-3 py-2.5 rounded-full bg-primary text-on-primary hover:bg-primary-container active:scale-95 transition-all text-sm font-semibold"
                                >
                                    <ArrowLeftRight :size="16" aria-hidden="true" />
                                    <span>Transfer</span>
                                </button>

                                <button
                                    @click="openAllocation"
                                    type="button"
                                    class="inline-flex items-center justify-center gap-1.5 px-3 py-2.5 rounded-full bg-surface-container-lowest text-on-surface hover:bg-surface-container-low active:scale-95 transition-all text-sm font-semibold"
                                >
                                    <Settings :size="16" aria-hidden="true" />
                                    <span>Alokasi</span>
                                </button>
                            </footer>
                        </section>

                        <!-- Your Pockets -->
                        <section aria-label="Your pockets" class="flex flex-col gap-4">
                            <div class="flex items-baseline justify-between gap-2">
                                <h2 class="font-headline text-[22px] font-bold tracking-[-0.4px] text-on-surface">
                                    Pocket Kamu
                                </h2>
                                <button
                                    @click="openAllocation"
                                    class="inline-flex items-center gap-1 text-sm font-semibold text-on-surface hover:underline"
                                >
                                    <span>Atur</span>
                                    <ArrowUpRight :size="15" aria-hidden="true" />
                                </button>
                            </div>

                            <!-- Filter Tabs -->
                            <div role="tablist" aria-label="Filter pockets" class="grid grid-cols-3 p-1 rounded-full bg-surface-container">
                                <button
                                    v-for="tab in [
                                        { id: 'all', label: 'Semua' },
                                        { id: 'spending', label: 'Harian' },
                                        { id: 'saving', label: 'Tabungan' },
                                    ]"
                                    :key="tab.id"
                                    role="tab"
                                    :aria-selected="pocketFilter === tab.id"
                                    @click="pocketFilter = tab.id as 'all' | 'spending' | 'saving'"
                                    :class="[
                                        'py-2 px-3 rounded-full text-sm font-semibold text-center transition-colors',
                                        pocketFilter === tab.id ? 'bg-primary text-on-primary' : 'text-on-surface-variant hover:text-on-surface',
                                    ]"
                                >
                                    {{ tab.label }}
                                </button>
                            </div>

                            <!-- 2-Column Pockets Grid -->
                            <div class="grid grid-cols-2 gap-2 items-stretch">
                                <!-- Daily Pangan Card -->
                                <div
                                    v-if="pocketFilter !== 'saving'"
                                    @click="openKeypad(POCKET_IDS.PANGAN)"
                                    class="cursor-pointer h-full bg-peach text-on-peach rounded-[24px] p-4 flex flex-col justify-between gap-4 hover:opacity-90 transition-opacity"
                                >
                                    <header class="flex items-center justify-between gap-1">
                                        <div class="flex items-center gap-1.5 min-w-0">
                                            <ShoppingBag :size="16" class="text-coral shrink-0" aria-hidden="true" />
                                            <h3 class="font-title text-[15px] font-semibold truncate">Pangan Hari Ini</h3>
                                        </div>
                                    </header>
                                    <div class="flex flex-col gap-1.5">
                                        <div class="flex items-baseline gap-1 flex-wrap">
                                            <span
                                                :class="[
                                                    'font-headline text-[18px] font-bold tabular-nums',
                                                    dailyPanganStats.remainingToday < 0 ? 'text-neon-danger' : 'text-on-surface',
                                                ]"
                                            >
                                                {{ formatRupiah(dailyPanganStats.remainingToday) }}
                                            </span>
                                        </div>
                                        <p class="text-[12px] text-on-surface-variant">
                                            Target {{ formatRupiah(dailyPanganStats.dailyTarget) }}/hari
                                        </p>
                                    </div>
                                </div>

                                <!-- Dynamic Pocket Cards -->
                                <div
                                    v-for="(pocket, idx) in filteredPockets"
                                    :key="pocket.id"
                                    @click="openKeypad(pocket.id)"
                                    :class="[
                                        'cursor-pointer h-full rounded-[24px] p-4 flex flex-col justify-between gap-4 transition-colors',
                                        getPocketCardTone(idx),
                                    ]"
                                >
                                    <header class="flex items-center justify-between gap-1">
                                        <div class="flex items-center gap-1.5 min-w-0">
                                            <component :is="resolveIcon(pocket.icon)" :size="16" class="shrink-0" aria-hidden="true" />
                                            <h3 class="font-title text-[15px] font-semibold truncate">{{ pocket.name }}</h3>
                                        </div>
                                        <span
                                            :class="[
                                                'font-mono text-[10px] font-bold uppercase shrink-0',
                                                pocketStats[pocket.id]?.isOver ? 'text-neon-danger' : 'text-success',
                                            ]"
                                        >
                                            {{ pocketStats[pocket.id]?.isOver ? "OVER" : "AMAN" }}
                                        </span>
                                    </header>

                                    <div class="flex flex-col gap-2">
                                        <div class="flex flex-col">
                                            <span
                                                :class="[
                                                    'font-headline text-[18px] font-bold tabular-nums truncate',
                                                    pocketStats[pocket.id]?.isOver ? 'text-neon-danger' : 'text-on-surface',
                                                ]"
                                            >
                                                {{ formatRupiah(store.pocketBalances[pocket.id] || 0) }}
                                            </span>
                                            <span class="text-[12px] text-on-surface-variant tabular-nums truncate">
                                                / {{ formatRupiah(pocket.allocation) }}
                                            </span>
                                        </div>

                                        <!-- 5-Segment Pill Indicator -->
                                        <div class="grid grid-cols-5 gap-1" aria-hidden="true">
                                            <span
                                                v-for="seg in 5"
                                                :key="seg"
                                                :class="[
                                                    'h-1.5 rounded-full transition-all',
                                                    seg <= getFilledSegments(pocket.id, pocket.allocation)
                                                        ? pocketStats[pocket.id]?.isOver
                                                            ? 'bg-neon-danger'
                                                            : 'bg-primary'
                                                        : 'bg-lavender',
                                                ]"
                                            ></span>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </section>

                        <!-- Recent Moves Preview -->
                        <section aria-label="Recent pocket activity" class="flex flex-col gap-4">
                            <div class="flex items-baseline justify-between gap-2">
                                <h2 class="font-headline text-[22px] font-bold tracking-[-0.4px] text-on-surface">
                                    Aktivitas Terakhir
                                </h2>
                                <button @click="openHistory" class="inline-flex items-center gap-1 text-sm font-semibold text-on-surface hover:underline">
                                    <span>Lihat semua</span>
                                    <ArrowUpRight :size="15" aria-hidden="true" />
                                </button>
                            </div>

                            <div v-if="recentTransactions.length === 0" class="bg-surface-container-lowest rounded-[24px] p-6 text-center text-on-surface-variant text-sm">
                                Belum ada transaksi bulan ini.
                            </div>

                            <div v-else class="flex flex-col gap-2">
                                <article
                                    v-for="tx in recentTransactions"
                                    :key="tx.id"
                                    class="bg-surface-container-lowest rounded-[24px] p-4 flex items-center justify-between gap-4"
                                >
                                    <div class="flex items-center gap-4 min-w-0">
                                        <div
                                            :class="[
                                                'w-12 h-12 rounded-[16px] flex items-center justify-center shrink-0',
                                                tx.type === 'expense' ? 'bg-peach text-on-peach' : 'bg-lavender-soft text-on-lavender-soft',
                                            ]"
                                        >
                                            <component
                                                :is="tx.type === 'expense' ? resolveIcon(getPocket(tx.fromPocketId)?.icon || 'ShoppingBag') : tx.isRollover ? PiggyBank : ArrowLeftRight"
                                                :size="18"
                                            />
                                        </div>
                                        <div class="flex flex-col gap-0.5 min-w-0">
                                            <span class="text-[11px] font-semibold uppercase tracking-[0.4px] text-on-surface-variant truncate">
                                                {{ formatDateTime(tx.timestamp) }}
                                                <template v-if="tx.type === 'expense'"> · {{ getPocket(tx.fromPocketId)?.name || "Pocket" }}</template>
                                                <template v-else> · Transfer</template>
                                            </span>
                                            <h3 class="font-title text-[16px] font-semibold text-on-surface truncate">
                                                <span v-if="tx.type === 'expense'">{{ tx.note || getPocket(tx.fromPocketId)?.name || "Pengeluaran" }}</span>
                                                <span v-else-if="tx.isRollover">Pangan Rollover</span>
                                                <span v-else>{{ getPocket(tx.fromPocketId)?.name }} → {{ getPocket(tx.toPocketId)?.name }}</span>
                                            </h3>
                                        </div>
                                    </div>
                                    <span
                                        :class="[
                                            'font-title text-[16px] font-semibold tabular-nums shrink-0',
                                            tx.type === 'expense' ? 'text-on-surface' : 'text-success',
                                        ]"
                                    >
                                        {{ tx.type === "expense" ? "-" : "+" }}{{ formatRupiah(tx.amount).replace("Rp", "").trim() }}
                                    </span>
                                </article>
                            </div>
                        </section>
                    </div>
                </Transition>
            </main>

            <!-- Floating Add Expense Button -->
            <div v-if="!showAllocation" class="fixed bottom-24 right-5 z-30 md:right-[calc(50%-13rem)]">
                <button
                    @click="openKeypad()"
                    class="w-14 h-14 bg-coral text-on-coral rounded-full flex items-center justify-center shadow-[0_8px_24px_rgba(16,185,129,0.35)] hover:scale-95 active:scale-90 transition-transform"
                    aria-label="Tambah pengeluaran baru"
                >
                    <Plus :size="28" :stroke-width="2.5" />
                </button>
            </div>

            <!-- Floating iPhone-Style Glassmorphism Dock Navigation -->
            <nav
                aria-label="Primary navigation"
                class="fixed bottom-4 left-4 right-4 max-w-[calc(28rem-2rem)] mx-auto rounded-[28px] bg-surface-container-lowest/65 backdrop-blur-xl border border-white/10 shadow-[0_12px_40px_rgba(0,0,0,0.55)] px-3 py-2 z-20"
            >
                <ul class="grid grid-cols-4 items-center gap-1">
                    <li>
                        <button
                            @click="openDashboard"
                            class="w-full flex flex-col items-center gap-1 py-1 rounded-[20px] transition-colors"
                            :aria-current="!showHistory && !showPerformance && !showAllocation ? 'page' : undefined"
                        >
                            <span
                                :class="[
                                    'inline-flex items-center justify-center px-4 py-1 rounded-full transition-colors',
                                    !showHistory && !showPerformance && !showAllocation ? 'bg-coral text-on-coral' : 'text-on-surface-variant',
                                ]"
                            >
                                <LayoutGrid :size="20" />
                            </span>
                            <span class="text-[11px] font-semibold" :class="!showHistory && !showPerformance && !showAllocation ? 'text-on-surface' : 'text-on-surface-variant'">
                                Pockets
                            </span>
                        </button>
                    </li>
                    <li>
                        <button
                            @click="openHistory"
                            class="w-full flex flex-col items-center gap-1 py-1 rounded-[20px] transition-colors"
                            :aria-current="showHistory ? 'page' : undefined"
                            aria-label="Tampilkan Riwayat"
                        >
                            <span
                                :class="[
                                    'inline-flex items-center justify-center px-4 py-1 rounded-full transition-colors',
                                    showHistory ? 'bg-coral text-on-coral' : 'text-on-surface-variant',
                                ]"
                            >
                                <Clock :size="20" />
                            </span>
                            <span class="text-[11px] font-semibold" :class="showHistory ? 'text-on-surface' : 'text-on-surface-variant'">
                                Riwayat
                            </span>
                        </button>
                    </li>
                    <li>
                        <button
                            @click="openPerformance"
                            class="w-full flex flex-col items-center gap-1 py-1 rounded-[20px] transition-colors"
                            :aria-current="showPerformance ? 'page' : undefined"
                            aria-label="Tampilkan Performance"
                        >
                            <span
                                :class="[
                                    'inline-flex items-center justify-center px-4 py-1 rounded-full transition-colors',
                                    showPerformance ? 'bg-coral text-on-coral' : 'text-on-surface-variant',
                                ]"
                            >
                                <BarChart3 :size="20" />
                            </span>
                            <span class="text-[11px] font-semibold" :class="showPerformance ? 'text-on-surface' : 'text-on-surface-variant'">
                                Laporan
                            </span>
                        </button>
                    </li>
                    <li>
                        <button
                            @click="openAllocation"
                            class="w-full flex flex-col items-center gap-1 py-1 rounded-[20px] transition-colors"
                            :aria-current="showAllocation ? 'page' : undefined"
                            aria-label="Tampilkan Alokasi"
                        >
                            <span
                                :class="[
                                    'inline-flex items-center justify-center px-4 py-1 rounded-full transition-colors',
                                    showAllocation ? 'bg-coral text-on-coral' : 'text-on-surface-variant',
                                ]"
                            >
                                <Settings :size="20" />
                            </span>
                            <span class="text-[11px] font-semibold" :class="showAllocation ? 'text-on-surface' : 'text-on-surface-variant'">
                                Alokasi
                            </span>
                        </button>
                    </li>
                </ul>
            </nav>
        </div>

        <KeypadModal :is-open="isKeypadOpen" :initial-pocket-id="selectedKeypadPocketId" @close="isKeypadOpen = false" @save="handleAddExpense" />
        <TransferModal :is-open="isTransferOpen" @close="isTransferOpen = false" />
    </div>
</template>

<style scoped>
.fade-enter-active,
.fade-leave-active {
    transition:
        opacity 0.2s ease,
        transform 0.2s ease;
}
.fade-enter-from,
.fade-leave-to {
    opacity: 0;
    transform: translateY(10px);
}

.list-enter-active,
.list-leave-active {
    transition: all 0.3s ease;
}
.list-enter-from,
.list-leave-to {
    opacity: 0;
    transform: translateX(-30px);
}

.no-scrollbar::-webkit-scrollbar {
    display: none;
}
.no-scrollbar {
    -ms-overflow-style: none;
    scrollbar-width: none;
}
</style>
