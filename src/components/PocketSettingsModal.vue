/**
 * @module components/PocketSettingsModal.vue
 * @description Budget allocation modal for managing pocket settings.
 * Allows editing the monthly fund (total income), setting per-pocket allocations,
 * creating custom pockets (with icon/color pickers), and deleting custom pockets.
 * The Saving pocket auto-receives any unallocated remainder.
 *
 * Props: `isOpen` — controls modal visibility.
 * Emits: `close` — dismiss or save all allocations.
 */
<script setup lang="ts">
import { ref, computed, watch, nextTick, onMounted } from 'vue';
import { Trash2, Plus, AlertCircle, PiggyBank } from 'lucide-vue-next';
import { AVAILABLE_ICONS, AVAILABLE_COLORS, formatRupiah, vibrate, parseAmount } from '../types';
import { useStore } from '../store';
import { resolveIcon } from '../iconMap';

const props = defineProps<{
    isOpen: boolean;
    asPage?: boolean;
}>();

const emit = defineEmits<{
    (e: 'close'): void;
}>();

const store = useStore();

const monthlyFund = ref(0);
const localAllocations = ref<Record<string, number>>({});
const editingId = ref<string | null>(null);
const editValueStr = ref('0');

// Custom pocket form state
const showAddForm = ref(false);
const newPocketName = ref('');
const newPocketIcon = ref('Sparkles');
const newPocketColor = ref(AVAILABLE_COLORS[0].class);
const newPocketAllocation = ref(0);

// Template ref for autofocus on the add-pocket name input when the form opens.
const newNameInputRef = ref<HTMLInputElement | null>(null);

function syncFromStore() {
    monthlyFund.value = store.totalAllocation;
    const allocs: Record<string, number> = {};
    store.pockets.forEach(p => {
        allocs[p.id] = p.allocation;
    });
    localAllocations.value = allocs;
    editingId.value = null;
    showAddForm.value = false;
    resetAddForm();
}

onMounted(() => {
    if (props.isOpen || props.asPage) {
        syncFromStore();
    }
});

watch(
    () => props.isOpen,
    newVal => {
        if (newVal) {
            syncFromStore();
        }
    }
);

// Calculate total allocated to all pockets except Saving and Leftover
const totalAllocatedExceptSaving = computed(() => {
    return Object.entries(localAllocations.value)
        .filter(([id]) => id !== 'saving' && id !== 'leftover')
        .reduce((sum, [, amount]) => sum + amount, 0);
});

// Calculate how much goes into Saving pocket
const calculatedSavingAllocation = computed(() => {
    return Math.max(0, monthlyFund.value - totalAllocatedExceptSaving.value);
});

// Validation check: ensure allocations do not exceed monthly fund
const isAllocationValid = computed(() => {
    return monthlyFund.value >= totalAllocatedExceptSaving.value;
});

function handleEditClick(pocketId: string) {
    vibrate(10);
    editingId.value = pocketId;
    editValueStr.value = (localAllocations.value[pocketId] || 0).toString();
}

function handleMonthlyFundEditClick() {
    vibrate(10);
    editingId.value = 'monthly_fund';
    editValueStr.value = monthlyFund.value.toString();
}

function handleKeyPress(key: string) {
    vibrate(10);
    if (key === 'DEL') {
        editValueStr.value = editValueStr.value.length > 1 ? editValueStr.value.slice(0, -1) : '0';
    } else if (key === '000') {
        if (editValueStr.value === '0') return;
        if (editValueStr.value.length + 3 > 15) return;
        editValueStr.value += '000';
    } else {
        if (editValueStr.value.length >= 15) return;
        editValueStr.value = editValueStr.value === '0' ? key : editValueStr.value + key;
    }
}

function handleSaveField() {
    if (editingId.value) {
        vibrate([20, 20]);
        const value = parseAmount(editValueStr.value);

        if (editingId.value === 'monthly_fund') {
            monthlyFund.value = value;
        } else {
            // Use reassign-then-delete style so Vue 3 reactivity stays consistent
            // even when downstream computed depend on the key's existence.
            localAllocations.value = { ...localAllocations.value, [editingId.value]: value };
        }
        editingId.value = null;
    }
}

function resetAddForm() {
    newPocketName.value = '';
    newPocketIcon.value = 'Sparkles';
    newPocketColor.value = AVAILABLE_COLORS[0].class;
    newPocketAllocation.value = 0;
}

// Focus the name input when the add form opens (autofocus attribute won't
// re-fire inside a Vue transition element on subsequent opens).
watch(showAddForm, open => {
    if (open) {
        nextTick(() => {
            newNameInputRef.value?.focus();
        });
    }
});

function handleAddPocket() {
    if (!newPocketName.value.trim()) return;

    vibrate([20, 50]);
    const newId = store.addPocket(newPocketName.value.trim(), newPocketAllocation.value, newPocketColor.value, newPocketIcon.value);

    localAllocations.value = { ...localAllocations.value, [newId]: newPocketAllocation.value };
    showAddForm.value = false;
    resetAddForm();
}

function handleDeletePocket(id: string) {
    if (window.confirm('Yakin ingin menghapus pocket ini? Sisa saldonya akan dipindahkan ke Saving (Tabungan).')) {
        vibrate([50, 20]);
        store.deletePocket(id, 'saving');

        // Remove from local allocations state without using `delete` on a reactive
        // property; rebuild a fresh object so reactivity stays consistent.
        const next: Record<string, number> = {};
        for (const [key, value] of Object.entries(localAllocations.value)) {
            if (key !== id) next[key] = value;
        }
        localAllocations.value = next;
    }
}

function handleSaveAll() {
    if (!isAllocationValid.value) return;

    vibrate([30, 50, 30]);

    // Update all allocations including the computed saving pocket
    const finalAllocations = { ...localAllocations.value };
    finalAllocations['saving'] = calculatedSavingAllocation.value;
    finalAllocations['leftover'] = 0; // Leftover allocation is always 0

    store.updateAllAllocations(finalAllocations);
    emit('close');
}
</script>

<template>
    <Transition name="fade">
        <div v-if="isOpen && !asPage" class="fixed inset-0 bg-black/65 backdrop-blur-xs z-40" @click="$emit('close')"></div>
    </Transition>

    <Transition :name="asPage ? 'fade' : 'slide-up'">
        <div
            v-if="isOpen || asPage"
            :class="[
                asPage
                    ? 'flex flex-col gap-5'
                    : 'fixed bottom-0 left-0 right-0 max-w-md mx-auto bg-surface-container-lowest border-t border-x border-outline-variant rounded-t-[24px] z-50 flex flex-col overflow-hidden',
            ]"
            :style="asPage ? undefined : 'padding-bottom: env(safe-area-inset-bottom); height: 90vh'"
        >
            <!-- Drag Handle (modal only) -->
            <div v-if="!asPage" class="w-10 h-1 rounded-full bg-outline-variant mx-auto mt-3 shrink-0"></div>

            <!-- Modal / Page Header -->
            <div :class="['flex justify-between items-center', asPage ? '' : 'px-6 py-4 border-b border-outline-variant']">
                <div>
                    <h2 class="text-on-surface font-headline font-bold" :class="asPage ? 'text-[22px]' : 'text-base'">Alokasi &amp; Pengaturan Pocket</h2>
                    <p v-if="asPage" class="text-xs text-on-surface-variant mt-0.5">Atur budget bulanan &amp; pocket kamu</p>
                </div>
                <button v-if="!asPage" @click="$emit('close')" class="text-on-surface-variant hover:text-on-surface text-sm font-semibold transition-colors">Batal</button>
            </div>

            <!-- Main Content Area -->
            <div :class="['space-y-5', asPage ? '' : 'flex-1 overflow-y-auto p-6 no-scrollbar']">
                <!-- Monthly Fund Section -->
                <div class="bg-lime p-5 rounded-[24px]">
                    <div class="flex justify-between items-center mb-2">
                        <span class="text-on-surface-variant text-[11px] uppercase font-semibold tracking-[0.4px]">Total Saldo Bulanan (Income)</span>
                    </div>

                    <div v-if="editingId === 'monthly_fund'" class="flex gap-2">
                        <div class="flex-1 bg-surface text-on-surface font-mono text-xl p-2.5 rounded-[12px] flex items-center justify-end tabular-nums">
                            {{ (parseAmount(editValueStr) || 0).toLocaleString('id-ID') }}
                        </div>
                        <button @click="handleSaveField" class="bg-coral text-on-coral px-5 font-semibold rounded-full text-xs">Set</button>
                    </div>
                    <div v-else class="flex justify-between items-end">
                        <div class="text-coral font-headline text-3xl font-extrabold tabular-nums">
                            {{ formatRupiah(monthlyFund) }}
                        </div>
                        <button @click="handleMonthlyFundEditClick" class="text-coral text-xs font-semibold underline">Ubah Saldo</button>
                    </div>
                </div>

                <!-- Allocation Status Warning if Overbudget -->
                <div v-if="!isAllocationValid" class="bg-neon-danger/15 border border-neon-danger/40 p-4 rounded-[16px] flex items-center gap-3 text-neon-danger">
                    <AlertCircle :size="20" class="shrink-0" />
                    <div class="text-xs font-mono">
                        Total alokasi ({{ formatRupiah(totalAllocatedExceptSaving) }}) melebihi Saldo Bulanan ({{ formatRupiah(monthlyFund) }}). Kurangi alokasi pocket Anda!
                    </div>
                </div>

                <!-- Automatic saving allocation output -->
                <div class="bg-lavender-soft p-5 rounded-[20px] flex justify-between items-center gap-3">
                    <div>
                        <div class="flex items-center gap-2 text-coral text-[11px] uppercase font-semibold tracking-[0.4px]">
                            <PiggyBank :size="14" />
                            Alokasi Tabungan (Saving)
                        </div>
                        <div class="text-xs text-on-surface-variant mt-1">Sisa saldo bulanan yang tidak dialokasikan</div>
                    </div>
                    <div class="text-success font-headline text-xl font-bold tabular-nums shrink-0">
                        {{ formatRupiah(calculatedSavingAllocation) }}
                    </div>
                </div>

                <!-- Pocket List -->
                <div class="space-y-3">
                    <div class="flex justify-between items-center">
                        <h3 class="text-on-surface-variant text-[11px] uppercase font-semibold tracking-[0.4px]">Daftar Pockets</h3>
                        <button @click="showAddForm = !showAddForm" class="flex items-center gap-1 text-xs text-coral font-semibold">
                            <Plus :size="14" /> {{ showAddForm ? 'Tutup' : 'Tambah Pocket' }}
                        </button>
                    </div>

                    <!-- Add Pocket Form -->
                    <Transition name="fade">
                        <div v-if="showAddForm" class="bg-surface p-5 rounded-[20px] border border-outline-variant space-y-4">
                            <div>
                                <label class="text-on-surface-variant text-[11px] uppercase font-semibold block mb-1">Nama Pocket</label>
                                <input
                                    ref="newNameInputRef"
                                    v-model="newPocketName"
                                    type="text"
                                    placeholder="e.g. Belanja, Kado"
                                    class="w-full bg-surface-container border border-outline-variant px-3 py-2.5 text-on-surface text-sm rounded-[12px] focus:outline-none focus:border-coral"
                                    aria-label="Nama Pocket Baru"
                                />
                            </div>

                            <!-- Icon selector -->
                            <div>
                                <label class="text-on-surface-variant text-[11px] uppercase font-semibold block mb-2">Pilih Icon</label>
                                <div class="flex gap-2 overflow-x-auto pb-2 no-scrollbar">
                                    <button
                                        v-for="iconName in AVAILABLE_ICONS"
                                        :key="iconName"
                                        @click="newPocketIcon = iconName"
                                        :class="[
                                            'w-10 h-10 rounded-[12px] flex items-center justify-center shrink-0 transition-colors',
                                            newPocketIcon === iconName ? 'bg-coral text-on-coral' : 'bg-surface-container text-on-surface-variant hover:bg-surface-container-high',
                                        ]"
                                    >
                                        <component :is="resolveIcon(iconName)" :size="18" />
                                    </button>
                                </div>
                            </div>

                            <!-- Color selector -->
                            <div>
                                <label class="text-on-surface-variant text-[11px] uppercase font-semibold block mb-2">Pilih Warna</label>
                                <div class="flex gap-2 overflow-x-auto pb-2 no-scrollbar">
                                    <button
                                        v-for="color in AVAILABLE_COLORS"
                                        :key="color.name"
                                        @click="newPocketColor = color.class"
                                        :class="[
                                            'px-3 py-2 rounded-full shrink-0 text-xs font-semibold border transition-all',
                                            color.class,
                                            newPocketColor === color.class ? 'border-white scale-95' : 'border-transparent opacity-60',
                                        ]"
                                    >
                                        {{ color.name }}
                                    </button>
                                </div>
                            </div>

                            <button
                                @click="handleAddPocket"
                                :disabled="!newPocketName.trim()"
                                class="w-full bg-coral text-on-coral font-semibold py-3 rounded-full text-sm disabled:opacity-40 disabled:cursor-not-allowed"
                            >
                                Buat Pocket Baru
                            </button>
                        </div>
                    </Transition>

                    <!-- Pocket List Items -->
                    <div class="space-y-2">
                        <div
                            v-for="pocket in store.pockets.filter(p => p.id !== 'saving' && p.id !== 'leftover')"
                            :key="pocket.id"
                            class="bg-surface p-4 rounded-[20px] border border-outline-variant flex flex-col gap-3"
                        >
                            <div class="flex justify-between items-center">
                                <div class="flex items-center gap-2.5">
                                    <div :class="['w-8 h-8 rounded-[10px] flex items-center justify-center', pocket.colorClass]">
                                        <component :is="resolveIcon(pocket.icon)" :size="14" />
                                    </div>
                                    <div>
                                        <span class="text-sm font-semibold text-on-surface">{{ pocket.name }}</span>
                                        <span v-if="pocket.isSystem" class="text-[10px] text-on-surface-variant ml-2 uppercase font-mono">System</span>
                                    </div>
                                </div>

                                <button v-if="!pocket.isSystem" @click="handleDeletePocket(pocket.id)" class="text-neon-danger hover:opacity-80 transition-opacity p-1">
                                    <Trash2 :size="16" />
                                </button>
                            </div>

                            <div v-if="editingId === pocket.id" class="flex gap-2">
                                <div class="flex-1 bg-surface-container text-on-surface font-mono text-lg p-2.5 rounded-[12px] flex items-center justify-end tabular-nums">
                                    {{ (parseAmount(editValueStr) || 0).toLocaleString('id-ID') }}
                                </div>
                                <button @click="handleSaveField" class="bg-coral text-on-coral px-5 font-semibold rounded-full text-xs">Set</button>
                            </div>
                            <div v-else class="flex justify-between items-end">
                                <div>
                                    <div class="text-on-surface-variant text-[10px] uppercase tracking-[0.4px]">Alokasi Bulanan</div>
                                    <div class="text-on-surface font-headline text-xl font-bold tabular-nums">
                                        {{ formatRupiah(localAllocations[pocket.id] || 0) }}
                                    </div>
                                </div>
                                <button @click="handleEditClick(pocket.id)" class="text-coral text-xs font-semibold underline">Ubah Alokasi</button>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Numeric Keypad Area for allocations -->
            <Transition name="expand">
                <div v-if="editingId" :class="['overflow-hidden shrink-0', asPage ? 'bg-surface-container-lowest rounded-[24px] p-2 border border-outline-variant' : 'bg-surface border-t border-outline-variant']">
                    <div class="grid grid-cols-3 gap-1.5 p-1">
                        <button
                            v-for="key in ['1', '2', '3', '4', '5', '6', '7', '8', '9', '000', '0', 'DEL']"
                            :key="key"
                            @click="handleKeyPress(key)"
                            class="bg-surface-container rounded-[14px] h-12 flex items-center justify-center text-xl font-mono font-bold active:bg-primary active:text-on-primary transition-colors text-on-surface"
                        >
                            <template v-if="key === 'DEL'">
                                <svg
                                    xmlns="http://www.w3.org/2000/svg"
                                    width="20"
                                    height="20"
                                    viewBox="0 0 24 24"
                                    fill="none"
                                    stroke="currentColor"
                                    stroke-width="2.5"
                                    stroke-linecap="round"
                                    stroke-linejoin="round"
                                >
                                    <path d="M20 5H9l-7 7 7 7h11a2 2 0 0 0 2-2V7a2 2 0 0 0-2-2Z" />
                                    <line x1="18" y1="9" x2="12" y2="15" />
                                    <line x1="12" y1="9" x2="18" y2="15" />
                                </svg>
                            </template>
                            <template v-else>
                                {{ key }}
                            </template>
                        </button>
                    </div>
                </div>
            </Transition>

            <!-- Save and Submit Actions -->
            <div :class="[asPage ? 'sticky bottom-24 z-20 py-2 bg-surface/80 backdrop-blur-md rounded-full' : 'p-4 bg-surface border-t border-outline-variant']">
                <button
                    @click="handleSaveAll"
                    :disabled="!isAllocationValid"
                    :class="[
                        'w-full font-semibold py-3.5 rounded-full transition-colors text-base shadow-lg',
                        isAllocationValid ? 'bg-coral text-on-coral active:opacity-90' : 'bg-surface-container text-on-surface-variant cursor-not-allowed',
                    ]"
                >
                    Simpan Alokasi
                </button>
            </div>
        </div>
    </Transition>
</template>

<style scoped>
.fade-enter-active,
.fade-leave-active {
    transition: opacity 0.2s ease;
}
.fade-enter-from,
.fade-leave-to {
    opacity: 0;
}

.slide-up-enter-active,
.slide-up-leave-active {
    transition: transform 0.3s cubic-bezier(0.16, 1, 0.3, 1);
}
.slide-up-enter-from,
.slide-up-leave-to {
    transform: translateY(100%);
}

.expand-enter-active,
.expand-leave-active {
    transition: height 0.2s ease;
    height: 196px;
}
.expand-enter-from,
.expand-leave-to {
    height: 0;
}

.no-scrollbar::-webkit-scrollbar {
    display: none;
}
.no-scrollbar {
    -ms-overflow-style: none;
    scrollbar-width: none;
}
</style>
