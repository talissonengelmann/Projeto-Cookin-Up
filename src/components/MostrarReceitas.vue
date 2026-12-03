<script lang="ts">
import type { PropType } from 'vue';
import { obterReceitas } from '@/http';
import type IReceita from '@/interfaces/Ireceita';
import BotaoPrincipal from './BotaoPrincipal.vue';
import CardReceita from './CardReceita.vue';

function normalizarIngrediente(ingrediente: string): string {
  return ingrediente
    .normalize('NFD')
    .replace(/[\u0300-\u036f]/g, '')
    .trim()
    .toLocaleLowerCase('pt-BR');
}

export default {
  props: {
    ingredientes: { type: Array as PropType<string[]>, required: true }
  },
  data() {
    return {
      todasAsReceitas: [] as IReceita[],
      carregando: true,
      erroAoCarregar: false
    };
  },
  computed: {
    ingredientesSelecionadosNormalizados(): Set<string> {
      return new Set(this.ingredientes.map(normalizarIngrediente));
    },
    receitasPossiveis(): IReceita[] {
      return this.todasAsReceitas.filter((receita) => {
        const ingredientes = receita.ingredientes.map(normalizarIngrediente);

        return ingredientes.length > 0 &&
          ingredientes.every((ingrediente) =>
            this.ingredientesSelecionadosNormalizados.has(ingrediente)
          );
      });
    },
    receitasQuasePossiveis(): IReceita[] {
      return this.todasAsReceitas.filter((receita) => {
        const ingredientes = receita.ingredientes.map(normalizarIngrediente);
        const ingredientesDisponiveis = ingredientes.filter((ingrediente) =>
          this.ingredientesSelecionadosNormalizados.has(ingrediente)
        );
        const ingredientesFaltantes = ingredientes.filter((ingrediente) =>
          !this.ingredientesSelecionadosNormalizados.has(ingrediente)
        );

        return ingredientesDisponiveis.length > 0 &&
          ingredientesFaltantes.length >= 1 &&
          ingredientesFaltantes.length <= 3;
      });
    },
    totalDeReceitas(): number {
      return this.receitasPossiveis.length + this.receitasQuasePossiveis.length;
    }
  },
  async created() {
    try {
      this.todasAsReceitas = await obterReceitas();
    } catch (erro) {
      console.error('Não foi possível carregar as receitas:', erro);
      this.erroAoCarregar = true;
    } finally {
      this.carregando = false;
    }
  },
  components: { BotaoPrincipal, CardReceita },
  emits: ['editarReceitas']
};
</script>

<template>
  <section class="mostrar-receitas">
    <h1 class="cabecalho titulo-receitas">Receitas</h1>

    <p v-if="carregando" class="paragrafo-lg resultados-encontrados">
      Buscando receitas...
    </p>

    <div v-else-if="erroAoCarregar" class="receitas-nao-encontradas">
      <p class="paragrafo-lg receitas-nao-encontradas__info">
        Não foi possível carregar as receitas agora. Tente novamente.
      </p>
    </div>

    <template v-else>
      <p class="paragrafo-lg resultados-encontrados">
        Encontramos {{ totalDeReceitas }} receita(s) para sua lista.
      </p>

      <section v-if="receitasPossiveis.length" class="grupo-receitas">
        <h2 class="paragrafo-lg titulo-grupo">Você já pode preparar</h2>
        <p class="paragrafo informacoes">
          Estas receitas usam somente os ingredientes que você selecionou.
        </p>

        <ul class="receitas">
          <li v-for="receita of receitasPossiveis" :key="receita.nome">
            <CardReceita :receita="receita" />
          </li>
        </ul>
      </section>

      <section v-if="receitasQuasePossiveis.length" class="grupo-receitas">
        <h2 class="paragrafo-lg titulo-grupo">Outras possibilidades</h2>
        <p class="paragrafo informacoes">
          Estas receitas também combinam com parte dos ingredientes que você tem em casa.
        </p>

        <ul class="receitas">
          <li v-for="receita of receitasQuasePossiveis" :key="receita.nome">
            <CardReceita :receita="receita" />
          </li>
        </ul>
      </section>

      <div v-if="totalDeReceitas === 0" class="receitas-nao-encontradas">
        <p class="paragrafo-lg receitas-nao-encontradas__info">
          Não encontramos receitas que combinem com os ingredientes selecionados.
          Vamos tentar outra combinação?
        </p>
        <img src="../assets/images/sem-receitas.png"
          alt="Desenho de um ovo quebrado. A gema tem um rosto com uma expressão triste.">
      </div>
    </template>

    <BotaoPrincipal texto="Editar lista" @click="$emit('editarReceitas')" />
  </section>
</template>

<style scoped>
.mostrar-receitas {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  width: 100%;
}

.titulo-receitas {
  color: var(--verde-medio, #3D6D4A);
  margin-bottom: 1.5rem;
}

.resultados-encontrados {
  color: var(--verde-medio, #3D6D4A);
  margin-bottom: 1.5rem;
}

.grupo-receitas {
  width: 100%;
  margin-bottom: 3.5rem;
}

.titulo-grupo {
  color: var(--verde-medio, #3D6D4A);
  margin-bottom: 0.5rem;
}

.informacoes {
  margin-bottom: 2rem;
}

.receitas {
  display: flex;
  justify-content: center;
  gap: 1.5rem;
  flex-wrap: wrap;
}

.receitas-nao-encontradas {
  margin-bottom: 2rem;
}

.receitas-nao-encontradas__info {
  margin-bottom: 0.5rem;
}

@media only screen and (max-width: 767px) {
  .grupo-receitas {
    margin-bottom: 2rem;
  }
}
</style>
