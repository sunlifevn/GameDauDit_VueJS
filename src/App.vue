<template>
  <div class="App">
    <div class="App-header">
      <h1 class="App-logo">Lucky Money</h1>
      <p class="App-disclaimer">Lưu ý: Dự án được xây dựng với mục đích giải trí và học tập. Vui lòng không sử dụng vào các mục đích khác.</p>
      <div v-if="items[0].score !== '' || items[1].score !== ''" class="App-rule">
        <strong>Gọi số:</strong>
        <span>{{ goiCaiText }}</span>
        <span>{{ order === 'asc' ? 'To ăn' : 'Bé ăn' }}</span>
      </div>

      <div v-if="items[0].score === '' && items[1].score === ''" class="App-form">
        <div class="form-group">
          <RadioGroup v-model:value="order">
            <Radio value="asc">To ăn</Radio>
            <Radio value="desc">Bé ăn</Radio>
          </RadioGroup>
        </div>
        <div class="form-group">
          <RadioGroup v-model:value="mode">
            <Radio value="fast">Chơi nhanh</Radio>
            <Radio value="freedom">Chơi tự do</Radio>
          </RadioGroup>
        </div>
        
        <div v-if="mode === 'fast'" class="form-group">
          <label>Gọi số:</label>
          <Select class="form-select" v-model:value="fastMode" style="width: 220px;">
            <SelectOption :value="1">Tổng động viên</SelectOption>
            <SelectOption :value="2">Tổng 1, 3, 5, 7</SelectOption>
            <SelectOption :value="3">Tổng 2, 4, 6, 8</SelectOption>
            <SelectOption :value="4">Tổng các số chẵn</SelectOption>
            <SelectOption :value="5">Tổng các số lẻ</SelectOption>
          </Select>
        </div>

        <div v-if="mode === 'freedom'" class="form-group form-group--freedom">
          <label>Chọn tổng các số thứ tự:</label>
          <CheckboxGroup
            :class="freeMode.length === 1 ? 'ant-checkbox-group--disabled' : ''"
            style="width: 100%"
            v-model:value="freeMode"
            :options="freedomOptions"
          />
        </div>
      </div>

      <div class="App-list">
        <AppMoney
          v-for="(item, index) in items"
          :key="index"
          :serial="item.serial"
          :score="item.score"
          :result="item.result"
          @start="start"
          @end="(e, enough) => handleEnd(item, e, enough)"
          @clickNHold="(e) => clickNHold(item, e)"
        />
      </div>

      <div class="App-action">
        <button
          v-if="items[0].score !== '' || items[1].score !== ''"
          @click="handleReset"
          class="ant-btn ant-btn-dangerous"
        >
          <span>Chơi lại</span>
        </button>

        <button
          v-if="
            items[0].result === '' &&
            items[1].result === '' &&
            items[0].score !== '' &&
            items[1].score !== ''
          "
          @click="handleFight"
          class="ant-btn ant-btn-primary ant-btn-background-ghost"
        >
          <span>Xem kết quả</span>
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted } from 'vue';
import {
  RadioGroup,
  Radio,
  Select,
  SelectOption,
  CheckboxGroup,
  notification
} from 'ant-design-vue';
import AppMoney from './components/AppMoney.vue';
import './assets/App.css';

// Notification Setup
const openNotification = (placement) => {
  notification.info({
    message: 'Chưa nặn đủ thời gian',
    description: 'Nhấn và giữ tới khi thanh lực đầy',
    placement,
  });
};

// Initial State
const initItem = () => [
  { serial: '', score: '', result: '' },
  { serial: '', score: '', result: '' },
];

const order = ref('asc');
const mode = ref('fast');
const fastMode = ref(1);
const freeMode = ref([1, 2, 3]);

const items = ref(initItem());

onMounted(() => {
  const localItems = localStorage.getItem('moneyItems');
  if (localItems) {
    items.value = JSON.parse(localItems);
  }
});

// Watcher to save to localStorage
watch(items, (newItems) => {
  localStorage.setItem('moneyItems', JSON.stringify(newItems));
}, { deep: true });

// Checkbox Options
const freedomOptions = [
  { label: '1', value: 1 },
  { label: '2', value: 2 },
  { label: '3', value: 3 },
  { label: '4', value: 4 },
  { label: '5', value: 5 },
  { label: '6', value: 6 },
  { label: '7', value: 7 },
  { label: '8', value: 8 },
];

// Computed text rules
const goiCaiText = computed(() => {
  if (mode.value === 'fast') {
    switch (fastMode.value) {
      case 1: return 'Tổng động viên';
      case 2: return 'Tổng 1, 3, 5, 7';
      case 3: return 'Tổng 2, 4, 6, 8';
      case 4: return 'Tổng các số chẵn';
      case 5: return 'Tổng các số lẻ';
    }
  }
  return `Tổng các số thứ tự [${freeMode.value.join(', ')}]`;
});

// Game actions
const start = () => {
  console.log('START HOLD');
};

const clickNHold = (item, e) => {
  const index = items.value.indexOf(item);
  if (index !== -1) {
    items.value[index] = {
      serial: '',
      score: '',
      result: '',
      loading: true,
    };
  }
  console.log('HOLD COMPLETED');
};

const handleEnd = (item, e, enough) => {
  const index = items.value.indexOf(item);
  if (index === -1) return;
  
  if (e) e.stopPropagation();

  if (!enough) {
    console.log('NOT ENOUGH HOLD');
    openNotification('bottomRight');
    return;
  }

  // Generate serial
  const max = 99999999;
  const min = 0;
  const randomNumber = Math.floor(Math.random() * (max - min + 1)) + min;
  const fullRandomString = randomNumber.toString().padStart(8, '0');

  const arr = fullRandomString.split('').map((val) => parseInt(val, 10));
  let score = 0;

  if (mode.value === 'fast') {
    switch (fastMode.value) {
      case 2:
        score = arr.filter((e, i) => i % 2 === 0).reduce((a, b) => a + b) % 10;
        break;
      case 3:
        score = arr.filter((e, i) => i % 2 === 1).reduce((a, b) => a + b) % 10;
        break;
      case 4:
        score = arr.filter((e) => e % 2 === 0).reduce((a, b) => a + b, 0) % 10;
        break;
      case 5:
        score = arr.filter((e) => e % 2 === 1).reduce((a, b) => a + b, 0) % 10;
        break;
      default:
        score = arr.reduce((a, b) => a + b) % 10;
    }
  } else {
    let totalScore = 0;
    for (const i of freeMode.value) {
      totalScore += arr[i - 1];
    }
    score = totalScore % 10;
  }

  if (score === 0) {
    score = 10;
  }

  items.value[index] = {
    serial: fullRandomString,
    score: score,
    result: '',
  };
};

const handleFight = () => {
  const score1 = Number(items.value[0].score);
  const score2 = Number(items.value[1].score);

  if (!score1 || !score2) return;

  const compareAsc = (s1, s2) => s1 > s2 ? 'win' : s1 === s2 ? 'draw' : 'lose';
  const compareDesc = (s1, s2) => s1 < s2 ? 'win' : s1 === s2 ? 'draw' : 'lose';

  if (order.value === 'asc') {
    items.value[0].result = compareAsc(score1, score2);
    items.value[1].result = compareAsc(score2, score1);
  } else {
    items.value[0].result = compareDesc(score1, score2);
    items.value[1].result = compareDesc(score2, score1);
  }
};

const handleReset = () => {
  items.value = initItem();
  order.value = 'asc';
  mode.value = 'fast';
  fastMode.value = 1;
};
</script>
