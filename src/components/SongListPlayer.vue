<template>
  <div class="w-full max-w-md sm:max-w-lg md:max-w-xl lg:max-w-2xl mx-auto rounded-md shadow dark:shadow-gray-800 p-4 sm:p-6 lg:p-8 transition-colors duration-500 text-gray-800 dark:text-white">
    <section class="flex items-center p-2 mb-4 justify-center">
      <img src="../assets/spotify1.svg" class="w-9 h-9 md:w-14 md:h-14 mr-4" alt="spotify icon" />
      <h1 class="text-xl sm:text-2xl font-bold">Currently Playing</h1>
    </section>

    <section class="p-2">
      <ul id="playlist" class="flex-1 flex flex-col items-center h-fit sm:max-h-[560px] overflow-y-auto ">
        <SongListItem
          v-for="song in songs"
          :key="song.id"
          :song="song"
          :isPlaying="currentPlayingSongId === song.id && !isPaused"
          @play-song="playSong"
          @pause-song="pauseSong"
          @open-download-modal="openDownloadModal" @open-more-info-modal="openNotificationModal" :rotateContent="false"
          />
      </ul>
    </section>

    <div v-if="currentSong" class="mt-8 p-4 bg-gray-100 dark:bg-gray-800 rounded-lg shadow-inner">
      <h2 class="text-xl font-semibold mb-2">Reproduciendo:</h2>
      <div class="flex items-center space-x-2 sm:space-x-4">
        <div class="mx-2 p-3 border border-gray-400 rounded-full grid place-center">
          <font-awesome-icon :class="isPaused ? 'animate-none' : 'animate-spin transition-700 ' " :icon="['fas', 'music']" class="text-blue-500 size-5 sm:size-6 md:size-7" />
        </div>

        <img
          :src="currentSong.albumArt || 'https://via.placeholder.com/100/0000FF/FFFFFF?text=Album'"
          alt="Album Cover"
          class="w-16 h-16 rounded object-cover"
        />
        <div class="">
          <p class="font-bold">{{ currentSong.name }}</p>
          <p class="text-sm text-gray-600 dark:text-gray-400">{{ currentSong.artist }}</p>
        </div>
        <button @click="toggleGlobalPlayPause" class="relative ml-auto p-2.5 md:p-3 grid place-center rounded-full transition-colors"
          :class="isPaused ? 'bg-blue-500 hover:bg-blue-700 text-white' : 'bg-blue-500 hover:bg-blue-700 text-white'">
          <font-awesome-icon v-if="isPaused" :icon="['fas', 'play']" class="w-5 h-5 text-white" />
          <font-awesome-icon v-else :icon="['fas', 'pause']" class="w-5 h-5 text-white" />
        </button>
      </div>
    </div>

    <audio ref="audioPlayer" @ended="onSongEnded" @canplay="onCanPlay" @waiting="onWaiting" @error="onAudioError"></audio>

    <DownloadModal
      :is-open="isDownloadModalOpen"
      :song="songToDownload"
      @close="closeDownloadModal"
      @confirm="executeDownload"
    />

    <NotificationModal
      :is-open="isNotificationModalOpen"
      :title="notificationModalTitle"
      :message="notificationModalMessage"
      :type="notificationModalType"
      @close="closeNotificationModal"
    />

    </div>
</template>

<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from 'vue';
import SongListItem from './player/SongListItem.vue';
// import BarAnimationSong from './skeletons/BarAnimationSong.vue'; // No se usa directamente en este template

// Importar los componentes modales
import DownloadModal from './modals/DownloadModal.vue';
import NotificationModal from './modals/NotificationModal.vue';
// import ConfirmModal from './modals/ConfirmModal.vue'; // Si lo necesitas

const songs = ref([
  { id: '1', name: 'Chaachacha', artist: 'JOSEAN LOG', albumArt: 'https://imgs.search.brave.com/o1pQeBVOmGmmueFh02GOjT537xAwcieq1OIesvUGGgo/rs:fit:500:0:1:0/g:ce/aHR0cHM6Ly9pMS5z/bmRjZG4uY29tL2Fy/dHdvcmtzLTAwMDMy/ODE2MzMzMS1oMGJq/dTctdDEwODB4MTA4/MC5qcGc', audioSrc: '/music/Chachacha.mp3'},
  { id: '2', name: 'Me gusta todo de ti', artist: 'BANDA EL RECODO', albumArt: 'https://imgs.search.brave.com/7UPM8kbzX0kbAcO8u3h3qMg59iCXUam2jdtG5rjw1-Q/rs:fit:500:0:1:0/g:ce/aHR0cHM6Ly9zLm14/bWNkbi5uZXQvaW1h/Z2VzLXN0b3JhZ2Uv/YWxidW1zLzkvNy83/LzAvOC80LzI4NDgw/Nzc5XzUwMF81MDAu/anBn', audioSrc: '/music/Me Gusta Todo De Ti.mp3'},
  { id: '3', name: 'Que bonito es querer', artist: 'ULISES CHAYDEZ', albumArt: 'https://i.pinimg.com/1200x/55/1e/17/551e174f95c2a53b45b9d18434383074.jpg', audioSrc: '/music/Que Bonito Es Querer.mp3'},
  { id: '4', name: 'Mañana voy a conquistarla', artist: 'GERARDO ORTIZ', albumArt: 'https://imgs.search.brave.com/4XmDM0q-5QPcRRJ4RjD3nvKWYcx-4N2quZGXLMGA14k/rs:fit:860:0:0:0/g:ce/aHR0cHM6Ly9pMS5z/bmRjZG4uY29tL2Fy/dHdvcmtzLUZMUUQy/dWhpSGcyaC0wLXQx/MDgweDEwODAuanBn', audioSrc: '/music/Mañana Voy A Conquistarla.mp3'},
  { id: '5', name: 'Mi vida eres tu', artist: 'VIRLAN GARCIA', albumArt: 'https://imgs.search.brave.com/s-Mi3JufEavmpxdk5a6GK-h6T807lAGyWWiJ7tF-C-U/rs:fit:860:0:0:0/g:ce/aHR0cHM6Ly9pLmF1/ZGlvbWFjay5jb20v/dmlybGFuLWdhcmNp/YS9mNWQ1OTU4Zjhh/LndlYnA_d2lkdGg9/MzYw', audioSrc: '/music/Mi Vida Eres Tu.mp3'},
  { id: '6', name: 'MMXXs', artist: 'VIRLAN GARCIA', albumArt: 'https://imgs.search.brave.com/m3c7fRUbScayY6mZtTkMDTVAi19U8at8uJI089DzFD4/rs:fit:860:0:0:0/g:ce/aHR0cHM6Ly93d3cu/c2Fwcy5jb20ubXgv/d3AtY29udGVudC91/cGxvYWRzLzIwMjAv/MDMvVmlybCVDMyVB/MW4tR2FyYyVDMyVB/RGEtTU1YWCVFMiU4/MCU5OXMuanBn', audioSrc: '/music/MMXXs.mp3'},
  { id: '7', name: 'Verano', artist: 'IRAM GUZMAN', albumArt: 'https://imgs.search.brave.com/KiWaFQIUDoThxp-dCG8WQcD-efY40k1nomB01K-eC9E/rs:fit:500:0:1:0/g:ce/aHR0cHM6Ly9jZG4t/aW1hZ2VzLmR6Y2Ru/Lm5ldC9pbWFnZXMv/Y292ZXIvYjRiNmQ2/M2M1MGE1MThmNWYx/NWVjOTE5ZGE5YWNm/MDkvMjAweDIwMC0w/MDAwMDAtODAtMC0w/LmpwZw', audioSrc: '/music/Verano.mp3'},
]);

const audioPlayer = ref(null);
const currentSong = ref(null);
const currentPlayingSongId = ref(null);
const isPaused = ref(true);
const isLoading = ref(false);
let playPromise = null;
let isProcessing = ref(false);

// --- ESTADO Y FUNCIONES PARA MODALES ---
// Download Modal
const isDownloadModalOpen = ref(false);
const songToDownload = ref(null);

const openDownloadModal = (song) => {
  songToDownload.value = song;
  isDownloadModalOpen.value = true;
};
const closeDownloadModal = () => {
  isDownloadModalOpen.value = false;
  songToDownload.value = null; // Limpiar la canción seleccionada
};
const executeDownload = (song) => {
  // Lógica de descarga que estaba en PlaylistItem, ahora centralizada aquí
  const link = document.createElement('a');
  link.href = song.audioSrc;
  const fileName = `${song.artist} - ${song.name}.mp3`.replace(/[^a-z0-9\-\_.]/gi, '_');
  link.download = fileName;
  document.body.appendChild(link);
  link.click();
  document.body.removeChild(link);

  // Opcional: mostrar una notificación de éxito después de la descarga
  openNotificationModal('success', '¡Descarga Iniciada!', `"${song.name}" se está descargando.`);
  closeDownloadModal(); // Cerrar el modal de descarga
};

// Notification Modal
const isNotificationModalOpen = ref(false);
const notificationModalTitle = ref('');
const notificationModalMessage = ref('');
const notificationModalType = ref('info');

const openNotificationModal = (type, title, message) => {
  notificationModalType.value = type;
  notificationModalTitle.value = title;
  notificationModalMessage.value = message;
  isNotificationModalOpen.value = true;
};
const closeNotificationModal = () => {
  isNotificationModalOpen.value = false;
};

// --- FIN ESTADO Y FUNCIONES PARA MODALES ---

const playSong = (songToPlay) => {
  if (isProcessing.value) return;

  isProcessing.value = true;
  if (currentPlayingSongId.value === songToPlay.id && !isPaused.value) return;

  audioPlayer.value.pause();
  audioPlayer.value.currentTime = 0;
  currentSong.value = songToPlay;
  currentPlayingSongId.value = songToPlay.id;
  audioPlayer.value.src = songToPlay.audioSrc;
  isLoading.value = true;

  playPromise = audioPlayer.value.play();
  playPromise?.then(() => {
    isPaused.value = false;
    isLoading.value = false;
    isProcessing.value = false;
  }).catch(err => {
    console.error("Error al iniciar reproducción:", err);
    // Mostrar un modal de error si la reproducción falla
    openNotificationModal('error', 'Error de Reproducción', `No se pudo reproducir "${songToPlay.name}".`);
    isPaused.value = true;
    isLoading.value = false;
    isProcessing.value = false;
  });
};

const pauseSong = (songToPause) => {
  if (isProcessing.value) return;

  isProcessing.value = true;
  if (currentPlayingSongId.value === songToPause.id) {
    audioPlayer.value.pause();
    isPaused.value = true;
  }
  isProcessing.value = false;
};

const toggleGlobalPlayPause = () => {
  if (!currentSong.value || isProcessing.value) return;

  isProcessing.value = true;
  if (isPaused.value) {
    playPromise = audioPlayer.value.play();
    playPromise?.then(() => {
      isPaused.value = false;
      isProcessing.value = false;
    }).catch(error => {
      console.error("Error al reanudar:", error);
      openNotificationModal('error', 'Error de Reproducción', `No se pudo reanudar la reproducción de "${currentSong.value.name}".`);
      isProcessing.value = false;
    });
  } else {
    audioPlayer.value.pause();
    isPaused.value = true;
    isProcessing.value = false;
  }
};

const onSongEnded = () => {
  const idx = songs.value.findIndex(s => s.id === currentPlayingSongId.value);
  if (idx !== -1 && idx < songs.value.length - 1) {
    playSong(songs.value[idx + 1]);
  } else {
    currentSong.value = null;
    currentPlayingSongId.value = null;
    isPaused.value = true;
    audioPlayer.value.src = '';
    openNotificationModal('info', 'Fin de la Lista', 'Has llegado al final de la playlist.');
  }
};

const onCanPlay = () => isLoading.value = false;
const onWaiting = () => isLoading.value = true;

const onAudioError = () => {
  console.error("Error al reproducir la canción. Verifica el archivo o formato.");
  openNotificationModal('error', 'Error de Archivo', 'Hubo un problema al cargar el archivo de música. Intenta con otra canción.');
  audioPlayer.value.pause();
  audioPlayer.value.src = '';
  currentSong.value = null;
  currentPlayingSongId.value = null;
  isPaused.value = true;
};

// Computed para alternar icono de play y bar de animación (mantener si se usa en otro lugar)
// const buttonIcon = computed(() => {
//   return isPaused.value ? ['fas', 'play'] : 'BarAnimationSong';
// });
</script>