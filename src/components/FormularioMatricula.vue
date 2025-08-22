<template>
  <div class="page">
    <div class="form-container">
      <h2 class="form-title">Formulário de Matrícula</h2>

      <form @submit.prevent="enviarFormulario" novalidate>
        <!-- Nome completo -->
        <div class="form-group">
          <label for="nome">Nome completo</label>
          <input
            v-model="form.nome"
            type="text"
            id="nome"
            @blur="tocarCampo('nome')"
          />
          <p v-if="erros.nome" class="erro">{{ erros.nome }}</p>
        </div>

        <!-- Email -->
        <div class="form-group">
          <label for="email">E-mail</label>
          <input
            v-model="form.email"
            type="email"
            id="email"
            @blur="tocarCampo('email')"
          />
          <p v-if="erros.email" class="erro">{{ erros.email }}</p>
        </div>

        <!-- Curso -->
        <div class="form-group">
          <label for="curso">Curso</label>
          <select
            v-model="form.curso"
            id="curso"
            @blur="tocarCampo('curso')"
          >
            <option value="">Selecione um curso</option>
            <option v-for="curso in cursos" :key="curso" :value="curso">
              {{ curso }}
            </option>
          </select>
          <p v-if="erros.curso" class="erro">{{ erros.curso }}</p>
        </div>

        <!-- Mensagem de sucesso -->
        <p v-if="mensagemSucesso" class="mensagem-sucesso">{{ mensagemSucesso }}</p>

        <!-- Botão -->
        <button
          type="submit"
          :disabled="enviando"
          class="botao"
        >
          <span v-if="!enviando">Enviar</span>
          <span v-else>Enviando...</span>
        </button>
      </form>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, reactive, onMounted } from "vue";
import axios from "axios";

// Estado do formulário
const form = reactive({
  nome: "",
  email: "",
  curso: ""
});

// Cursos (simulado local, poderia ser via fetch)
// const cursos = [
//   "Engenharia de Software",
//   "Ciência da Computação",
//   "Design UX/UI",
//   "Segurança da Informação"
// ];

// Cursos (serão carregados da API)
const cursos = ref<string[]>([]);

// Controle de erros
const erros = reactive({
  nome: "",
  email: "",
  curso: ""
});

// Campos já tocados (para UX antecipada)
const tocados = reactive({
  nome: false,
  email: false,
  curso: false
});

const enviando = ref(false);
const mensagemSucesso = ref("");

// URL base da API
const API_URL = "http://localhost:3000";

// Buscar cursos ao carregar a página
onMounted(async () => {
  try {
    const res = await axios.get(`${API_URL}/cursos`);
    cursos.value = res.data;
  } catch (err) {
    console.error("Erro ao buscar cursos:", err);
  }
});

// Função de validação
function validar() {
  erros.nome = form.nome.trim() ? "" : "O nome completo é obrigatório.";
  erros.email = /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email)
    ? ""
    : "Digite um e-mail válido.";
  erros.curso = form.curso ? "" : "Selecione um curso.";

  return !erros.nome && !erros.email && !erros.curso;
}

// Marca campo como tocado e revalida
function tocarCampo(campo: keyof typeof tocados) {
  tocados[campo] = true;
  validar();
}

// Envio do formulário



// function enviarFormulario() {
//   if (!validar()) return;

//   enviando.value = true;
//   mensagemSucesso.value = ""; // limpa mensagem anterior

//   setTimeout(() => {
//     // Exibe mensagem de sucesso no formulário
//     mensagemSucesso.value = `Matrícula realizada com sucesso para ${form.nome}!`;
//     enviando.value = false;
    // Resetar formulário
//     form.nome = "";
//     form.email = "";
//     form.curso = "";
//   }, 1500);
// }

async function enviarFormulario() {
  if (!validar()) return;

  enviando.value = true;
  mensagemSucesso.value = "";

  try {
    const res = await axios.post(`${API_URL}/matricula`, form);
    mensagemSucesso.value = res.data.mensagem;

    // Resetar formulário
    form.nome = "";
    form.email = "";
    form.curso = "";
  } catch (err: any) {
    if (err.response && err.response.data && err.response.data.erro) {
      mensagemSucesso.value = err.response.data.erro;
    } else {
      mensagemSucesso.value = "Erro ao enviar formulário.";
    }
  } finally {
    enviando.value = false;
  }
}
</script>

<style scoped>
/* Centralização da página */
.page {
  display: flex;
  justify-content: center;  /* centraliza horizontal */
  align-items: center;      /* centraliza vertical */
  min-height: 100vh;        /* ocupa altura total da tela */
  background: #ffffff;      /* fundo branco */
  margin: 0;
}

/* Container do formulário */
.form-container {
  max-width: 400px;
  width: 100%;
  background: white;
  border-radius: 12px;
  padding: 20px;
  box-shadow: 0 2px 6px rgba(0,0,0,0.1);
}

/* título do formulário */
.form-title {
  font-size: 20px;
  font-weight: bold;
  color: #444;
  margin-bottom: 15px;
  text-align: center;
}

/* grupo de campos */
.form-group {
  margin-bottom: 15px;
}

label {
  display: block;
  font-weight: 500;
  margin-bottom: 5px;
  color: #555;
}

input, select {
  width: 100%;
  padding: 8px;
  border: 1px solid #ccc;
  border-radius: 6px;
  font-size: 14px;
  transition: border-color 0.2s, box-shadow 0.2s;
}

input:focus, select:focus {
  border-color: #3b82f6; /* azul */
  outline: none;
  box-shadow: 0 0 0 2px rgba(59,130,246,0.3);
}

/* mensagens de erro */
.erro {
  color: #dc2626; /* vermelho */
  font-size: 13px;
  margin-top: 4px;
}

/* mensagem de sucesso */
.mensagem-sucesso {
  color: #16a34a; /* verde */
  font-size: 14px;
  font-weight: bold;
  margin-bottom: 10px;
  text-align: center;
}

/* botão */
.botao {
  width: 100%;
  background: #3b82f6;
  color: white;
  font-weight: bold;
  padding: 10px;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: background 0.2s, opacity 0.2s;
}

.botao:hover {
  background: #2563eb;
}

.botao:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
</style>

