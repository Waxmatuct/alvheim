<script setup>
import DiscoItem from './templates/DiscoItem.vue';
</script>
<template>
  <section id="discography" class="row discog">
    <h2 class="col title">Discography</h2>
    <div class="w-100"></div>
    <DiscoItem>
      <template #imgCover>
        <img src="../assets/images/i_et_fjort_fortid.jpg" alt="I Et Fjort Fortid">
      </template>
      <template #title>I Et Fjort Fortid</template>
      <template #formatYear>EP / 2009</template>
      <template #label><a href="http://gardarikamusikk.com" target="blank">Gardarika Musikk</a></template>
    </DiscoItem>
    <DiscoItem>
      <template #imgCover>
        <a href="https://mirkwoodproductions.bandcamp.com/album/forsvunnet-filosofem-a-tribute-to-burzum"
          target="_blank"><img src="../assets/images/forsvunnet_filosofem.jpg" alt="Forsvunnet Filosofem"></a>
      </template>
      <template #title>Forsvunnet Filosofem</template>
      <template #formatYear>Compilation / 2011</template>
      <template #label><a href="https://mirkwoodproductions.bandcamp.com/" target="blank">Mirkwood
          Productions</a></template>
    </DiscoItem>
    <DiscoItem>
      <template #imgCover>
        <img src="../assets/images/tribute_trondr_alastor_nefas_big.jpg" alt="A Tribute to Trondr Alastor Nefas">
      </template>
      <template #title>A Tribute to Trondr Alastor Nefas</template>
      <template #formatYear>Compilation / 2012</template>
      <template #label>Imago Mortis Productions</template>
    </DiscoItem>
    <DiscoItem>
      <template #imgCover>
        <a href="https://speedslaughter.bandcamp.com/album/a-funeral-moon-in-the-northern-sky-darkthrone-tribute"
          target="_blank"><img src="../assets/images/one_cold_night_in_norway.jpg" alt="One Cold Night In Norway"></a>
      </template>
      <template #title>One Cold Night In Norway</template>
      <template #formatYear>Compilation / 2015</template>
      <template #label><a href="https://speedslaughter.bandcamp.com/" target="blank">Speed Slaughter
          Productions</a></template>
    </DiscoItem>
  </section>
</template>
