<template>
  <div>
    <h1>Theres nothing much ABOUT here</h1>

    <p>Heres an options api counter xDxD</p>

    <div style="margin-top: 1rem;">
      <p><strong>Count:</strong> {{ count }}</p>

      <button @click="decrement" type="button">-</button>
      <button @click="increment" type="button" style="margin-left: .5rem;">+</button>
      <button @click="reset" type="button" style="margin-left: .5rem;">Reset</button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'OptionsApiCounter',
  data() {
    return {
      count: 0
    };
  },
  methods: {
    increment() {
      this.count += 1;
    },
    decrement() {
      this.count -= 1;
    },
    reset() {
      this.count = 0;
    }
  },
  computed: {
    isPositive() {
      return this.count > 0;
    }
  }
};
</script>

<style scoped>
button {
  padding: 0.4rem 0.6rem;
  border: 1px solid #ccc;
  background: #fff;
  cursor: pointer;
  border-radius: 4px;
}
button:hover {
  box-shadow: 0 0 0 2px rgba(0,0,0,0.03);
}
</style>
