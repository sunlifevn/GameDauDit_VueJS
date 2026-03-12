<template>
  <div :class="['App-money', result ? `App-money--${result}` : '']">
    <figure :class="['App-money__img', serial ? 'App-money__img--generated' : '']">
      <img src="@/assets/money.jpg" alt="" />
    </figure>
    <button
      v-if="!serial"
      class="App-money__btn"
      :class="{ cnh_holding: isHolding }"
      @mousedown="startHold"
      @mouseup="endHold"
      @mouseleave="endHold"
      @touchstart="startHold"
      @touchend="endHold"
    >
      <span class="App-money__btn-text">Nặn</span>
    </button>
    <span v-if="serial" class="App-money__serial">{{ serial }}</span>
    <strong v-if="result !== ''" class="App-money__score">{{ score }}</strong>
  </div>
</template>

<script setup>
import { ref } from 'vue';

const props = defineProps({
  serial: { type: String, default: '' },
  score: { type: [Number, String], default: '' },
  result: { type: String, default: '' },
});

const emit = defineEmits(['start', 'end', 'clickNHold']);

const holdTime = 1000; // 1 second
let holdTimer = null;
const isHolding = ref(false);
let holdComplete = ref(false);

const startHold = (e) => {
  if (e.type === 'touchstart') e.preventDefault(); // Prevent duplicate touch events
  isHolding.value = true;
  holdComplete.value = false;
  emit('start', e);

  holdTimer = setTimeout(() => {
    holdComplete.value = true;
    emit('clickNHold', e); // Emits when hold time is successfully reached
  }, holdTime);
};

const endHold = (e) => {
  if (!isHolding.value) return; // Ignore if not holding

  isHolding.value = false;
  if (holdTimer) {
    clearTimeout(holdTimer);
    holdTimer = null;
  }

  // Pass whether the hold requirement was fulfilled
  emit('end', e, holdComplete.value);
};
</script>

<style scoped>
/* Scoped styles specific to interactions */
.App-money__btn {
  position: absolute;
  right: 10px;
  bottom: 8px;
  cursor: pointer;
  box-shadow: 0 0 10px rgba(0, 0, 0, 0.3);
  background: burlywood;
  width: 104px;
  height: 37px;
  border: 1px solid #000;
  font-weight: 700;
  -webkit-user-select: none;
  -ms-user-select: none;
  user-select: none;
  overflow: hidden; /* To contain the inner overlay */
}

/* The text sits above the overlay */
.App-money__btn-text {
  position: relative;
  z-index: 2;
}

/* Fake fill bar */
.App-money__btn::before {
  content: "";
  position: absolute;
  top: 0;
  left: 0;
  height: 100%;
  width: 0%;
  background-color: rgba(255, 215, 235, 0.8); /* Light pink color overlay */
  z-index: 1;
}

/* Fill animation on hold */
.cnh_holding::before {
  animation: fill 1s forwards cubic-bezier(0, 0, 1, 1);
}

@keyframes fill {
  0% {
    width: 0%;
  }
  100% {
    width: 100%;
  }
}
</style>
