/**
 * @module components/TransferModal.vue
 * @description Inter-pocket transfer modal with source/destination selectors, numeric keypad,
 * and optional note. Validates that the transfer amount does not exceed the source pocket's
 * balance and that source/destination are different pockets.
 *
 * Props: `isOpen` — controls modal visibility.
 * Emits: `close` — dismiss the modal.
 */
<script setup lang="ts">
import { ref, computed, watch } from "vue";
import { ArrowLeftRight } from "lucide-vue-next";
import { formatRupiah, vibrate, parseAmount } from "../types";
import { useStore } from "../store";
import { resolveIcon } from "../iconMap";

const props = defineProps<{
    isOpen: boolean;
}>();

const emit = defineEmits<{
    (e: "close"): void;
}>();

const store = useStore();

const fromPocketId = ref("");
const toPocketId = ref("");
const amountStr = ref("0");
const transferNote = ref("");

watch(
    () => props.isOpen,
    (newVal) => {
        if (newVal) {
            amountStr.value = "0";
            transferNote.value = "";
            vibrate(10);
            // If there aren't at least 2 pockets we can't perform a transfer
            if (store.pockets.length < 2) {
                fromPocketId.value = store.pockets[0]?.id || "";
                toPocketId.value = "";
                return;
            }
            fromPocketId.value = store.pockets[0].id;
            const otherPocket = store.pockets.find((p) => p.id !== fromPocketId.value);
            toPocketId.value = otherPocket?.id ?? "";
        }
    },
);

const amount = computed(() => parseAmount(amountStr.value));

const fromPocketBalance = computed(() => {
    if (!fromPocketId.value) return 0;
    return store.pocketBalances[fromPocketId.value] || 0;
});

// Validation
const isTransferValid = computed(() => {
    return fromPocketId.value && toPocketId.value && fromPocketId.value !== toPocketId.value && amount.value > 0 && amount.value <= fromPocketBalance.value;
});

function handleKeyPress(key: string) {
    vibrate(10);
    if (key === "DEL") {
        amountStr.value = amountStr.value.length > 1 ? amountStr.value.slice(0, -1) : "0";
    } else if (key === "000") {
        if (amountStr.value === "0") return;
        if (amountStr.value.length + 3 > 15) return;
        amountStr.value += "000";
    } else {
        if (amountStr.value.length >= 15) return;
        amountStr.value = amountStr.value === "0" ? key : amountStr.value + key;
    }
}

function handleSave() {
    if (isTransferValid.value) {
        vibrate([30, 50, 30]);
        store.addTransfer(fromPocketId.value, toPocketId.value, amount.value, transferNote.value.trim() || undefined);
        emit("close");
    }
}

function selectFromPocket(id: string) {
    vibrate(10);
    fromPocketId.value = id;
    if (toPocketId.value === id) {
        toPocketId.value = store.pockets.find((p) => p.id !== id)?.id || "";
    }
}

function selectToPocket(id: string) {
    vibrate(10);
    toPocketId.value = id;
}
</script>

<template>
    <Transition name="fade">
        <div v-if="isOpen" class="fixed inset-0 bg-black/65 backdrop-blur-xs z-40" @click="$emit('close')"></div>
    </Transition>

    <Transition name="slide-up">
        <div v-if="isOpen" class="fixed bottom-0 left-0 right-0 max-w-md mx-auto bg-surface-container-lowest border-t border-x border-outline-variant rounded-t-[24px] z-50 flex flex-col overflow-hidden" style="padding-bottom: env(safe-area-inset-bottom); height: 90vh">
            <!-- Drag Handle -->
            <div class="w-10 h-1 rounded-full bg-outline-variant mx-auto mt-3 shrink-0"></div>

            <!-- Header -->
            <div class="px-6 py-4 flex justify-between items-center">
                <h2 class="text-on-surface font-headline font-bold text-base flex items-center gap-2">
                    <ArrowLeftRight :size="18" class="text-coral" />
                    Transfer Antar Pocket
                </h2>
                <button @click="$emit('close')" class="text-on-surface-variant hover:text-on-surface text-sm font-semibold transition-colors">Batal</button>
            </div>

            <!-- Display Card -->
            <div class="mx-4 p-5 rounded-[20px] bg-lime flex flex-col items-end">
                <div class="text-on-surface-variant text-[11px] mb-1 uppercase tracking-[0.4px] font-semibold">Jumlah Transfer</div>
                <div class="text-4xl font-mono font-bold tracking-tight text-on-surface overflow-hidden text-ellipsis whitespace-nowrap w-full text-right tabular-nums">
                    {{ amount > 0 ? formatRupiah(amount).replace("Rp", "").trim() : "0" }}
                </div>
                <div class="text-xs font-mono mt-1" :class="amount > fromPocketBalance ? 'text-neon-danger' : 'text-on-surface-variant'">Saldo Pengirim: {{ formatRupiah(fromPocketBalance) }}</div>
            </div>

            <!-- Scrollable Options -->
            <div class="flex-1 overflow-y-auto px-4 py-4 space-y-4 no-scrollbar">
                <!-- From Pocket Selector -->
                <div>
                    <label class="text-on-surface-variant text-[11px] uppercase font-semibold tracking-[0.4px] block mb-2">Dari Pocket (Sumber)</label>
                    <div class="flex gap-2 overflow-x-auto pb-1 no-scrollbar">
                        <button
                            v-for="pocket in store.pockets"
                            :key="`from-${pocket.id}`"
                            @click="selectFromPocket(pocket.id)"
                            :class="[
                                'px-3.5 py-2 rounded-full font-sans text-xs font-semibold whitespace-nowrap transition-colors flex items-center gap-2 border',
                                fromPocketId === pocket.id ? 'bg-primary text-on-primary border-transparent' : 'bg-surface-container text-on-surface-variant border-outline-variant hover:text-on-surface',
                            ]"
                        >
                            <component :is="resolveIcon(pocket.icon)" :size="12" />
                            <span>{{ pocket.name }} ({{ formatRupiah(store.pocketBalances[pocket.id] || 0) }})</span>
                        </button>
                    </div>
                </div>

                <!-- To Pocket Selector -->
                <div>
                    <label class="text-on-surface-variant text-[11px] uppercase font-semibold tracking-[0.4px] block mb-2">Ke Pocket (Tujuan)</label>
                    <div class="flex gap-2 overflow-x-auto pb-1 no-scrollbar">
                        <button
                            v-for="pocket in store.pockets.filter((p) => p.id !== fromPocketId)"
                            :key="`to-${pocket.id}`"
                            @click="selectToPocket(pocket.id)"
                            :class="[
                                'px-3.5 py-2 rounded-full font-sans text-xs font-semibold whitespace-nowrap transition-colors flex items-center gap-2 border',
                                toPocketId === pocket.id ? 'bg-primary text-on-primary border-transparent' : 'bg-surface-container text-on-surface-variant border-outline-variant hover:text-on-surface',
                            ]"
                        >
                            <component :is="resolveIcon(pocket.icon)" :size="12" />
                            <span>{{ pocket.name }} ({{ formatRupiah(store.pocketBalances[pocket.id] || 0) }})</span>
                        </button>
                    </div>
                </div>

                <!-- Optional Note -->
                <div>
                    <label class="text-on-surface-variant text-[11px] uppercase font-semibold tracking-[0.4px] block mb-2">Catatan (Optional)</label>
                    <input
                        v-model="transferNote"
                        type="text"
                        placeholder="e.g. Alokasi lebih pangan, Tambahan kos"
                        class="w-full bg-surface-container border border-outline-variant px-4 py-2.5 text-on-surface text-sm rounded-[14px] focus:outline-none focus:border-coral"
                        aria-label="Catatan Transfer"
                    />
                </div>
            </div>

            <!-- Custom Keypad -->
            <div class="grid grid-cols-3 gap-2 px-4 pb-3 shrink-0">
                <button
                    v-for="key in ['1', '2', '3', '4', '5', '6', '7', '8', '9', '000', '0', 'DEL']"
                    :key="key"
                    @click="handleKeyPress(key)"
                    class="bg-surface-container rounded-[14px] h-12 flex items-center justify-center text-xl font-mono font-bold hover:bg-surface-container-high active:bg-primary active:text-on-primary transition-colors text-on-surface"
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

            <!-- Save Button -->
            <div class="px-4 pb-4">
                <button
                    @click="handleSave"
                    :disabled="!isTransferValid"
                    :class="[
                        'h-14 w-full rounded-full font-sans font-semibold text-base transition-colors',
                        isTransferValid ? 'bg-coral text-on-coral active:opacity-90' : 'bg-surface-container text-on-surface-variant cursor-not-allowed',
                    ]"
                >
                    Lakukan Transfer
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

.no-scrollbar::-webkit-scrollbar {
    display: none;
}
.no-scrollbar {
    -ms-overflow-style: none;
    scrollbar-width: none;
}
</style>
