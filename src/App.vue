<template>
  <main class="container">
    <h1>Calculadora Aritmética</h1>

    <section class="card">
      <div class="row">
        <label>
          Número 1
          <input type="number" v-model.number="n1" placeholder="Ex: 10" />
        </label>

        <label>
          Operação
          <select v-model="op">
            <option value="+">Somar (+)</option>
            <option value="-">Subtrair (-)</option>
            <option value="*">Multiplicar (×)</option>
            <option value="/">Dividir (÷)</option>
          </select>
        </label>

        <label>
          Número 2
          <input type="number" v-model.number="n2" placeholder="Ex: 2" />
        </label>
      </div>

      <div class="result">
        <span class="label">Resultado </span>
        <span class="value">{{ resultadoFormatado }}</span>
      </div>

      <p v-if="erro" class="error">{{ erro }}</p>
    </section>
  </main>
</template>

<script setup>
import { computed, ref } from "vue";

const n1 = ref(0);
const n2 = ref(0);
const op = ref("+");

const erro = computed(() => (op.value === "/" && n2.value === 0 ? "Divisão por zero não existe." : ""));

const resultado = computed(() => {
  if (erro.value) return NaN;
  if (op.value === "+") return n1.value + n2.value;
  if (op.value === "-") return n1.value - n2.value;
  if (op.value === "*") return n1.value * n2.value;
  if (op.value === "/") return n1.value / n2.value;
  return NaN;
});

const resultadoFormatado = computed(() => {
  if (erro.value || Number.isNaN(resultado.value)) return "—";
  const r = Math.round((resultado.value + Number.EPSILON) * 1e10) / 1e10;
  return String(r);
});
</script>
