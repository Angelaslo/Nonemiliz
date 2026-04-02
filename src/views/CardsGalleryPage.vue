<!-- src/pages/CardsGallery.vue -->
<script setup>
import { computed } from 'vue'

import FlippingCard from '../components/FlippiCard.vue'

const cards = [
  {
    frontImage: '/img/11.jpeg',
    title: 'Para ti mi vida',
    message: 'Me encanta pasar cada momento a tu lado 🫶🏻.'
  },
    {
    frontImage: '/img/12.jpeg',
    title: 'Cada vez que te veo 🫶🏻',
    message: 'Me siento en paz y no puedo ocultar la inmesa felicidad que tu me provocas 🫶🏻.'
  },
  {
    frontImage: '/img/13.jpeg',
    title: 'AL mirarte a los ojos',
    message: 'Solo pienso en la inmensa felicidad que siento por ti y el sueño de poder tener un futuro a tu lado ❤️'
  },
    {
    frontImage: '/img/14.jpeg',
    title: 'Yo se que',
    message: 'He cometido muchos errores y me arrepiento de cada uno, pero si me das una oportunidad de demostrar lo mucho que me gustas prometo estar contigo y te hare la mas feliz 🫶🏻❤️'
  },
  {
    frontImage: '/img/15.jpg',
    title: 'Quiero 🫶🏻',
    message: 'Solo quiero que tu niña interior se sienta feliz y segura a mi lado 🫶🏻.'
  },
    {
    frontImage: '/img/16.jpg',
    title: 'Sabes',
    message: 'Se que somos dos aun jovenes sin un futuro definido, pero espero siempre seamos solo tu y yo contra el mundo 🫶🏻 .'
  },
    {
    frontImage: '/img/17.jpg',
    title: 'Recuerda ',
    message: 'Entonces, cada vez que te sientas mal puedes venir y contarme todo, porque yo siempre estoy y voy a estar aqui para escucharte esa personalidad linda y encantadora que TimeRanges, todas esas cosas son las que te hacen inigualable 🫶🏻 .'
  },
    {
    frontImage: '/img/18.jpeg',
    title: 'Tu cuerpo',
    message: 'Me encanta 🫶🏻 Pero sabes prefiero esos ojos lindos, esa sonrisa hermosa, esa personalidad linda y encantadora, todas esas cosas son las que te hacen inigualable 🫶🏻 .'
  },
]

const saludo = computed(() => {
  const hora = new Date().getHours()
  
  if (hora >= 6 && hora < 12) {
    return '¡Buenos días, tengas mi vida 🫶🏻!'
  } else if (hora >= 12 && hora < 19) {
    return '¡Buenas tardes, tengas mi vida 🫶🏻!'
  } else {
    return '¡Buenas noches, tengas mi vida 🫶🏻!'
  }
})



</script>

<template>
  <section class="px-6 py-10 min-h-screen bg-white dark:bg-gray-900 transition-colors duration-500">
    <div class="max-w-5xl mx-auto text-center mb-12">
      <h1 class="text-3xl sm:text-4xl font-bold text-gray-800 dark:text-white mb-10">Galería de Cartas</h1>
     
      <div class="w-xl h-fit border border-gray-200 border-2 border-dashed rounded p-4">
         <p> <span class="font-semibold text-lg text-current">{{  saludo  }}</span>, te dedico esto por bonita, te la dedico para darte  gracias por esos lindos momentos que paso contigo, y por los bellos momentos que que pasaran,   </p>
      <p>Bonito?.
        Bonito es verte sonreir, bonito es escuchar tu voz,
        bonitos son tus ojos, bonito es saber que te tengo en mi vida 🫶🏻
          

        </p>
      </div>
      <h1 class="mt-16 text-blue-500 text-4xl">
        Te dedico estas cards especiales que reflejan lo que siento por ti 🫶🏻
      </h1>

    </div>


    <div class="grid gap-8 grid-cols-1 sm:grid-cols-2 md:grid-cols-3">
      <FlippingCard
        v-for="(card, i) in cards"
        :key="i"
        :frontImage="card.frontImage"
        :title="card.title"
        :message="card.message"
        data-aos="fade-up"
        :data-aos-delay="i * 100"
      />
    </div>

    <div class="container mx-auto  p-2 flex text-center items-center gap-2 border-t mt-12">
        <router-link to="/" class="font-semibold text-lg text-blue-500 hover:underline font-caveat" > Seguir Explorando </router-link>
        <font-awesome-icon :icon="['fas', 'angles-right']" class="w-5 h-5 text-blue-500" />
    </div>

  </section>
</template>
