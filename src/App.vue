<template>
  <div class="container">
    <h1>Rudahigwa Puzzle Game</h1>

    <div class="puzzle">
      <div
        v-for="(tile, index) in tiles"
        :key="index"
        class="tile"
        :class="{ empty: tile === null }"
        :style="tileStyle(tile)"
        @click="moveTile(index)"
      ></div>
    </div>

    <div class="controls">
      <button @click="shuffleTiles">Start</button>
      <p>Moves: {{ moves }}</p>
    </div>

    <div v-if="won" class="win">
       🎉 Congratulations! Puzzle Solved.
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      tiles: [],
      moves: 0,
      won: false,
      size: 3
    };
  },

  mounted() {
    this.resetPuzzle();
  },

  methods: {
    resetPuzzle() {
      this.tiles = [0, 1, 2, 3, 4, 5, 6, 7, null];
      this.shuffleTiles();
    },

    shuffleTiles() {
      this.moves = 0;
      this.won = false;

      for (let i = 0; i < 100; i++) {
        const empty = this.tiles.indexOf(null);
        const neighbors = this.getNeighbors(empty);
        const random =
          neighbors[Math.floor(Math.random() * neighbors.length)];

        [this.tiles[empty], this.tiles[random]] = [
          this.tiles[random],
          this.tiles[empty]
        ];
      }
    },

    getNeighbors(index) {
      const neighbors = [];
      const row = Math.floor(index / this.size);
      const col = index % this.size;

      if (row > 0) neighbors.push(index - this.size);
      if (row < this.size - 1) neighbors.push(index + this.size);
      if (col > 0) neighbors.push(index - 1);
      if (col < this.size - 1) neighbors.push(index + 1);

      return neighbors;
    },

    moveTile(index) {
      const empty = this.tiles.indexOf(null);

      if (this.getNeighbors(empty).includes(index)) {
        [this.tiles[index], this.tiles[empty]] = [
          this.tiles[empty],
          this.tiles[index]
        ];

        this.moves++;
        this.checkWin();
      }
    },

    checkWin() {
      const solved = [0, 1, 2, 3, 4, 5, 6, 7, null];

      if (JSON.stringify(this.tiles) === JSON.stringify(solved)) {
        this.won = true;
      }
    },

    tileStyle(tile) {
      if (tile === null) return {};

      const row = Math.floor(tile / this.size);
      const col = tile % this.size;

      return {
        backgroundImage: "url('/src/assets/rudahigwa.jfif')",
        backgroundSize: "300px 300px",
        backgroundPosition: `-${col * 100}px -${row * 100}px`
      };
    }
  }
};
</script>