<script lang="ts">
import type { PropType } from 'vue';
import { obterReceitas } from '@/http';
import type IReceita from '@/interfaces/Ireceita';
import BotaoPrincipal from './BotaoPrincipal.vue';
import CardReceita from './CardReceita.vue';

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
    receitasPossiveis(): IReceita[] {
      return this.todasAsReceitas.filter((receita) =>
        receita.ingredientes.every((ingrediente) =>
          this.ingredientes.includes(ingrediente)
        )
      );
    },
    receitasQuasePossiveis(): IReceita[] {
      return this.todasAsReceitas.filter((receita) => {
        const ingredientesFaltantes = receita.ingredientes.filter(
          (ingrediente) => !this.ingredientes.includes(ingrediente)
        );

        return ingredientesFaltantes.length >= 1 && ingredientesFaltantes.length <= 3;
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
        <h2 class="paragrafo-lg titulo-grupo">Faltam até 3 ingredientes</h2>
        <p class="paragrafo informacoes">
          Estas receitas estão quase prontas. Confira o que falta em cada uma.
        </p>

        <ul class="receitas">
          <li v-for="receita of receitasQuasePossiveis" :key="receita.nome">
            <CardReceita :receita="receita" />
            <p class="paragrafo ingredientes-faltantes">
              Falta(m):
              {{ receita.ingredientes.filter(ingrediente => !ingredientes.includes(ingrediente)).join(', ') }}
            </p>
          </li>
        </ul>
      </section>

      <div v-if="totalDeReceitas === 0" class="receitas-nao-encontradas">
        <p class="paragrafo-lg receitas-nao-encontradas__info">
          Não encontramos receitas com esses ingredientes, nem opções com até 3 ingredientes faltando.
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

.ingredientes-faltantes {
  max-width: 17.625rem;
  margin: 0.75rem auto 0;
  color: var(--coral, #F0633C);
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
