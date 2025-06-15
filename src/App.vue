<script setup>
import FaceSeekWidget from "./components/FaceSeekWidget.vue";
const ref = import.meta.env.VITE_FACESEEK_REF || "YOURCODE";
</script>

<template>
  <main class="page">
    <h1>Who is your teen really talking to?</h1>
    <p>Teens get friend requests from people with attractive photos. Show them how to check where a photo comes from.</p>
    <FaceSeekWidget kind="face" :ref-code="ref" />
    <p><small>Teach the habit of checking; do not use it to track people down.</small></p>
  </main>
</template>

<style>
.page { max-width: 720px; margin: 2rem auto; padding: 0 1rem; font: 16px/1.6 system-ui, sans-serif; }
</style>
