<template>
  <div class="page">
    <div class="book-wrap" @click.capture="blockZoomClick" @dblclick.prevent>
      <Flipbook
        ref="flipbook"
        class="flipbook"
        :pages="pages"
        :startPage="initialPage"
        @flip-left-end="onFlipEnd"
        @flip-right-end="onFlipEnd"
      />
    </div>
  </div>
</template>

<script>
import Flipbook from "@gladesinger/flipbook-vue3";
import "@gladesinger/flipbook-vue3/dist/style.css";

export default {
  name: "App",
  components: { Flipbook },

  data() {
    return {
      pages: [],
      initialPage: 1,
      _down: { x: 0, y: 0, t: 0 },
    };
  },

  methods: {
    onFlipEnd(page) {
      const newHash = `#${page}`;
      if (window.location.hash !== newHash) window.location.hash = newHash;
    },

    // Disable click-to-zoom but allow drag/swipe flips
    blockZoomClick(e) {
      const dx = Math.abs((e.clientX || 0) - this._down.x);
      const dy = Math.abs((e.clientY || 0) - this._down.y);
      const dt = Date.now() - this._down.t;
      const isClick = dt < 300 && dx < 8 && dy < 8;

      if (isClick) {
        e.preventDefault();
        e.stopPropagation();
      }
    },
  },

  mounted() {
    const n = parseInt(window.location.hash.slice(1), 10);
    if (Number.isFinite(n) && n > 0) this.initialPage = n;

    this.pages = [
      null,
      "images/1.jpg",
      "images/2.jpg",
      "images/3.jpg",
      "images/4.jpg",
    ];

    const wrap = this.$el.querySelector(".book-wrap");
    wrap.addEventListener(
      "pointerdown",
      (e) => {
        this._down = { x: e.clientX || 0, y: e.clientY || 0, t: Date.now() };
      },
      { passive: true }
    );

    window.addEventListener("keydown", (e) => {
      const fb = this.$refs.flipbook;
      if (!fb) return;
      if (e.key === "ArrowLeft" && fb.canFlipLeft) fb.flipLeft();
      if (e.key === "ArrowRight" && fb.canFlipRight) fb.flipRight();
    });
  },
};
</script>

<style>
/* Hide scrollbars at the viewport level */
html,
body {
  height: 100%;
  margin: 0;
  overflow: hidden;
}

.page {
  position: fixed;
  inset: 0;
  display: grid;
  place-items: center;
}

/* Responsive background, locked */
.page::before {
  content: "";
  position: fixed;
  inset: 0;
  background: url("./assets/bg.png") no-repeat center;
  background-size: cover;
  z-index: -1;
  pointer-events: none;
}

/* ✅ Keep stage fixed (prevents misalignment) */
.book-wrap {
  height: 88vh;
  width: min(94vw, calc(88vh * 1.4287109375)); /* spread ratio */
  aspect-ratio: 2926 / 2048;

  position: relative;

  /* ✅ IMPORTANT: allow the flipping page to extend outside */
  overflow: visible;

  user-select: none;
  -webkit-user-select: none;
  touch-action: pan-x pan-y;

  /* ✅ Give 3D space so curved page doesn’t get clipped/flattened */
  perspective: 1800px;
  transform-style: preserve-3d;
}

.flipbook {
  width: 100%;
  height: 100%;
  transform-style: preserve-3d;
}

/* Keep images consistent (no crop) */
.flipbook img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: contain;
}

/* Reduce jitter/seams without breaking animation */
.flipbook,
.flipbook * {
  -webkit-backface-visibility: hidden;
  backface-visibility: hidden;
}
</style>
