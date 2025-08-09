<template>
  <div>
    <canvas
      width="300"
      height="200"
      ref="myChart"
      class="chart-canvas"
    />
  </div>
</template>

<script lang="ts" setup>
import { ref, onMounted, watch, nextTick } from 'vue';
import { Chart, registerables } from 'chart.js';

Chart.register(...registerables);

const myChart = ref(null);
let chart = null;

const isFullscreen = ref(false);

const props = defineProps({
  labels: {
    type: Array,
    required: true,
  },
  data: {
    type: Array,
    required: true,
  },
});

const initChart = () => {
  chart = new Chart(myChart.value, {
    type: 'radar',
    data: {
      labels: props.labels,
      datasets: [{
        label: 'Компетенции',
        backgroundColor: 'rgba(157, 175, 247, 0.2)',
        borderColor: 'rgb(157, 175, 247)',
        data: props.data,
      }],
    },
    options: {
      maintainAspectRatio: false,

      scales: {
        r: {
          min: 0,
          max: 10,
        },
        angleLines: {
                color: 'rgba(255, 255, 255, 0.1)' // цвет линий сетки
            },
            grid: {
                color: 'rgba(255, 255, 255, 0.1)' // цвет вспомогательных линий
            },
            pointLabels: { // вот это настройка для меток данных
                color: '#FFFFFF', // белый цвет текста
                font: {
                    size: 12 // размер шрифта
                }
            },
            ticks: {
                display: false, // скрыть цифры на шкале
                backdropColor: 'rgba(0, 0, 0, 0)' // цвет фона цифр
            }
      },
      plugins: {
        legend: {
          display: false,
        },
      },
    },
  });
};


onMounted(() => {
    initChart();

});

</script>

<style scoped>
</style>