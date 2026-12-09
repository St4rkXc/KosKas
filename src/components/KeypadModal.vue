/**
 * @module components/KeypadModal.vue
 * @description Expense entry modal with a numeric keypad and pocket selector.
 * Displays the current amount, allows pocket selection (excluding Saving/Leftover),
 * and emits the selected pocket ID and amount on save.
 *
 * Props: `isOpen` — controls modal visibility.
 * Emits: `close` — dismiss the modal; `save(pocketId, amount)` — submit the expense.
 */
<script setup lang="ts">
import { ref, computed, watch } from "vue";
import { formatRupiah, vibrate, parseAmount } from "../types";
import { useStore } from "../store";

const props = defineProps<{
    isOpen: boolean;
    initialPocketId?: string;
}>();

const emit = defineEmits<{
    (e: "close"): void;
    (e: "save", pocketId: string, amount: number): void;
}>();

const store = useStore();

const amountStr = ref("0");
const selectedPocketId = ref("pangan");

const selectablePockets = computed(() =>
    store.pockets.filter((p) => (p.id !== "saving" && p.id !== "leftover") || p.id === props.initialPocketId),
);

watch(
    () => props.isOpen,
    (newVal) => {
        if (newVal) {
            amountStr.value = "0";
            const availablePockets = selectablePockets.value;
            if (props.initialPocketId && availablePockets.some((p) => p.id === props.initialPocketId)) {
                selectedPocketId.value = props.initialPocketId;
            } else {
                selectedPocketId.value = availablePockets.find((p) => p.id === "pangan")?.id || availablePockets[0]?.id || "";
            }
            vibrate(10);
        }
    },
);

const amount = computed(() => parseAmount(amountStr.value));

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
    if (amount.value > 0 && selectedPocketId.value) {
        vibrate([30, 50, 30]);
        emit("save", selectedPocketId.value, amount.value);
        emit("close");
    }
}

function handlePocketSelect(id: string) {
    vibrate(10);
    selectedPocketId.value = id;
}
</script>

<template>
    <Transition name="fade">
        <div v-if="isOpen" class="fixed inset-0 bg-black/65 backdrop-blur-xs z-40" @click="$emit('close')"></div>
    </Transition>

    <Transition name="slide-up">
        <div v-if="isOpen" class="fixed bottom-0 left-0 right-0 max-w-md mx-auto bg-surface-container-lowest border-t border-x border-outline-variant rounded-t-[24px] z-50 flex flex-col overflow-hidden" style="padding-bottom: env(safe-area-inset-bottom)">
            <!-- Drag Handle -->
            <div class="w-10 h-1 rounded-full bg-outline-variant mx-auto mt-3 shrink-0"></div>

            <!-- Display Card -->
            <div class="mx-4 mt-3 p-5 rounded-[20px] bg-lime flex flex-col items-end">
                <div class="text-on-surface-variant text-[11px] mb-1 uppercase tracking-[0.4px] font-semibold">Pengeluaran</div>
                <div class="text-5xl font-mono font-bold tracking-tight text-on-surface overflow-hidden text-ellipsis whitespace-nowrap w-full text-right tabular-nums">
                    {{ amount > 0 ? formatRupiah(amount).replace("Rp", "").trim() : "0" }}
                </div>
            </div>

            <!-- Pocket Selector -->
            <div class="flex overflow-x-auto gap-2 px-4 py-3 no-scrollbar">
                <button
                    v-for="pocket in selectablePockets"
                    :key="pocket.id"
                    @click="handlePocketSelect(pocket.id)"
                    :class="[
                        'px-4 py-2 rounded-full font-sans text-sm font-semibold whitespace-nowrap transition-colors border',
                        selectedPocketId === pocket.id ? 'bg-primary text-on-primary border-transparent' : 'bg-surface-container text-on-surface-variant border-outline-variant hover:text-on-surface',
                    ]"
                >
                    {{ pocket.name }}
                </button>
            </div>

            <!-- Keypad -->
            <div class="grid grid-cols-3 gap-2 px-4 pb-3">
                <button
                    v-for="key in ['1', '2', '3', '4', '5', '6', '7', '8', '9', '000', '0', 'DEL']"
                    :key="key"
                    @click="handleKeyPress(key)"
                    class="bg-surface-container rounded-[16px] h-14 sm:h-16 flex items-center justify-center text-2xl font-mono font-bold hover:bg-surface-container-high active:bg-primary active:text-on-primary transition-colors text-on-surface"
                >
                    <template v-if="key === 'DEL'">
                        <svg
                            xmlns="http://www.w3.org/2000/svg"
                            width="24"
                            height="24"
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
                    :disabled="amount === 0 || !selectedPocketId"
                    :class="[
                        'h-14 w-full rounded-full font-sans font-semibold text-base transition-colors',
                        amount > 0 && selectedPocketId ? 'bg-coral text-on-coral active:opacity-90' : 'bg-surface-container text-on-surface-variant cursor-not-allowed',
                    ]"
                >
                    Simpan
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
