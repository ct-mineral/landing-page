<script setup lang="ts">
import { mdiChevronDown, mdiDownload, mdiFileDocumentOutline } from '@mdi/js'

interface Step {
  number: string
  title: string
  description: string
}

interface Doc {
  title: string
  description: string
  href?: string
}

interface Faq {
  question: string
  answer: string
}

/**
 * TODO: preencher quando os links estiverem prontos.
 * Enquanto estiverem vazios, a tela exibe "Inscrições em breve" e "Em breve" nos anexos.
 */
const REGISTRATION_FORM_URL = ''

const anchors = [
  { label: 'Sobre', hash: '#sobre' },
  { label: 'Quem pode participar', hash: '#requisitos' },
  { label: 'Etapas', hash: '#etapas' },
  { label: 'Documentação', hash: '#documentacao' },
  { label: 'Dúvidas', hash: '#duvidas' },
  { label: 'Downloads', hash: '#downloads' },
]

const highlights = ['Fluxo contínuo', 'Todos os campi', 'Todas as áreas', 'Servidores do IFRN']

const about = [
  {
    number: '01',
    title: 'Banco de pesquisadores',
    description:
      'O credenciamento forma um cadastro de servidores do IFRN dispostos a atuar em projetos de Pesquisa, Desenvolvimento e Inovação (PD&I) do Polo.',
    tags: ['Cadastro', 'PD&I'],
  },
  {
    number: '02',
    title: 'Atuação por perfil',
    description:
      'Quando surge um projeto, a coordenação consulta o banco em busca de servidores com formação e experiência compatíveis com a demanda.',
    tags: ['Seleção', 'Projetos'],
  },
  {
    number: '03',
    title: 'Integração entre campi',
    description:
      'Servidores de diferentes áreas e campi colaboram com a equipe do Polo, ampliando a capacidade de pesquisa e a conexão com o setor produtivo.',
    tags: ['Multidisciplinar', 'Cooperação'],
  },
]

const requirements = [
  {
    title: 'Vínculo:',
    text: 'ser servidor(a) ativo(a) do IFRN, docente ou técnico-administrativo, lotado(a) em qualquer campus.',
  },
  {
    title: 'Áreas:',
    text: 'todas as áreas do conhecimento são bem-vindas. O banco é construído conforme a diversidade de perfis.',
  },
  {
    title: 'Currículo:',
    text: 'manter o currículo Lattes atualizado, com a formação e a experiência em pesquisa e extensão.',
  },
  {
    title: 'Anuência:',
    text: 'ter ciência da chefia imediata para atuação em projetos, respeitando a carga horária institucional.',
  },
]

const areas = [
  'Mineração e Geologia',
  'Química',
  'Metalurgia e Materiais',
  'Engenharias',
  'Física e Matemática',
  'Tecnologia da Informação',
  'Dados e Planejamento',
  'Gestão e Inovação',
  'Comunicação',
  'Educação',
  'Meio Ambiente',
  'Saúde e Segurança',
]

const steps: Step[] = [
  {
    number: '01',
    title: 'Inscrição',
    description: 'Preencha o formulário online e envie a documentação solicitada.',
  },
  {
    number: '02',
    title: 'Análise',
    description: 'A comissão avalia o perfil e a documentação enviada.',
  },
  {
    number: '03',
    title: 'Credenciamento',
    description: 'Perfis aprovados passam a integrar o banco de pesquisadores do Polo.',
  },
  {
    number: '04',
    title: 'Convite para projetos',
    description: 'Quando houver demanda compatível, o servidor é convidado a atuar em um projeto.',
  },
]

const documentation = [
  {
    title: 'Formulário eletrônico',
    description: 'Dados pessoais, campus de lotação, área de atuação e interesses de pesquisa.',
  },
  {
    title: 'Currículo Lattes',
    description: 'Link do currículo atualizado na plataforma Lattes.',
  },
  {
    title: 'Declaração de interesse',
    description: 'Documento assinado, com ciência da chefia imediata.',
  },
]

const faqs: Faq[] = [
  {
    question: 'O credenciamento garante a participação em projetos?',
    answer:
      'Não. O credenciamento apenas integra o servidor ao banco de pesquisadores. A atuação depende da existência de projetos com demandas compatíveis com o seu perfil.',
  },
  {
    question: 'Servidores de qualquer campus podem se inscrever?',
    answer:
      'Sim. A chamada é aberta a servidores do IFRN de todos os campi e de todas as áreas do conhecimento.',
  },
  {
    question: 'Preciso atuar presencialmente em Currais Novos?',
    answer:
      'Depende do projeto. Cada demanda define o formato de atuação, que pode incluir atividades remotas, presenciais e visitas técnicas.',
  },
  {
    question: 'Posso atualizar meus dados depois de inscrito?',
    answer:
      'Sim. Entre em contato com a equipe do Polo para atualizar sua formação, área de atuação ou disponibilidade.',
  },
]

const documents: Doc[] = [
  {
    title: 'Edital da chamada pública',
    description: 'Normas e diretrizes gerais',
    href: '',
  },
  {
    title: 'Anexo I — Declaração de interesse',
    description: 'Assinatura e ciência da chefia imediata',
    href: '',
  },
  {
    title: 'Anexo II — Modelo de currículo',
    description: 'Orientações para o preenchimento',
    href: '',
  },
]
</script>

<template>
  <main class="registration-page">
    <section class="registration-hero">
      <div class="page-container hero-grid">
        <div>
          <span class="eyebrow">
            <span class="status-dot" aria-hidden="true"></span>
            Chamada pública · Fluxo contínuo
          </span>
          <h1>Banco de Pesquisadores <em>do Polo de Inovação IFRN.</em></h1>
          <p>
            Servidores do IFRN, de diversas áreas e campi, podem se credenciar para atuar como
            pesquisadores em projetos de Pesquisa, Desenvolvimento e Inovação do Polo.
          </p>

          <div class="hero-actions">
            <a
              v-if="REGISTRATION_FORM_URL"
              class="button-primary"
              :href="REGISTRATION_FORM_URL"
              target="_blank"
              rel="noopener noreferrer"
            >
              Inscreva-se agora
              <span aria-hidden="true">→</span>
            </a>
            <span v-else class="button-primary is-disabled" aria-disabled="true">
              Inscrições em breve
            </span>
            <RouterLink class="button-secondary" :to="{ hash: '#downloads' }">
              Ver edital
            </RouterLink>
          </div>
        </div>

        <div class="hero-summary" aria-label="Resumo da chamada">
          <span v-for="item in highlights" :key="item">{{ item }}</span>
        </div>
      </div>
    </section>

    <nav class="anchor-bar" aria-label="Seções da página">
      <div class="page-container anchor-list">
        <RouterLink v-for="anchor in anchors" :key="anchor.hash" :to="{ hash: anchor.hash }">
          {{ anchor.label }}
        </RouterLink>
      </div>
    </nav>

    <section id="sobre" class="about-section">
      <div class="page-container">
        <div class="section-heading">
          <span class="section-tag">Sobre a chamada</span>
          <h2>Um banco de servidores para fortalecer a pesquisa no Polo</h2>
          <p>
            A chamada pública reúne servidores interessados em colaborar com o Polo de Inovação,
            aproximando a competência técnica do IFRN das demandas de pesquisa e inovação.
          </p>
        </div>

        <div class="cards-grid">
          <article v-for="item in about" :key="item.number" class="info-card">
            <span class="card-number">{{ item.number }}</span>
            <h3>{{ item.title }}</h3>
            <p>{{ item.description }}</p>
            <div class="card-tags">
              <span v-for="tag in item.tags" :key="tag">{{ tag }}</span>
            </div>
          </article>
        </div>
      </div>
    </section>

    <section id="requisitos" class="requirements-section">
      <div class="page-container requirements-grid">
        <div>
          <div class="section-heading">
            <span class="section-tag">Quem pode participar</span>
            <h2>Requisitos para o credenciamento</h2>
          </div>

          <div class="requirements-box">
            <h3>Condições gerais</h3>
            <ul>
              <li v-for="item in requirements" :key="item.title">
                <strong>{{ item.title }}</strong> {{ item.text }}
              </li>
            </ul>
            <p>
              O credenciamento não gera vínculo adicional nem garante a participação em projetos.
            </p>
          </div>
        </div>

        <div class="areas-box">
          <h3>Áreas de interesse</h3>
          <p>Exemplos de áreas em que o Polo busca colaboradores:</p>
          <div class="card-tags">
            <span v-for="area in areas" :key="area">{{ area }}</span>
          </div>
        </div>
      </div>
    </section>

    <section id="etapas" class="steps-section">
      <div class="page-container">
        <div class="section-heading">
          <span class="section-tag">Etapas do processo</span>
          <h2>Da inscrição à atuação em um projeto</h2>
          <p>Entenda a jornada completa do servidor credenciado.</p>
        </div>

        <ol class="steps-grid">
          <li v-for="step in steps" :key="step.number" class="step-card">
            <span class="card-number">{{ step.number }}</span>
            <h3>{{ step.title }}</h3>
            <p>{{ step.description }}</p>
          </li>
        </ol>
      </div>
    </section>

    <section id="documentacao" class="documentation-section">
      <div class="page-container">
        <div class="section-heading">
          <span class="section-tag">Documentação necessária</span>
          <h2>O que você precisa para se inscrever</h2>
        </div>

        <div class="documentation-list">
          <article v-for="(doc, index) in documentation" :key="doc.title" class="doc-item">
            <span class="doc-index">{{ index + 1 }}</span>
            <div>
              <h3>{{ doc.title }}</h3>
              <p>{{ doc.description }}</p>
            </div>
          </article>
        </div>
      </div>
    </section>

    <section id="duvidas" class="faq-section">
      <div class="page-container faq-grid">
        <div class="section-heading">
          <span class="section-tag">Perguntas frequentes</span>
          <h2>Ficou com alguma dúvida?</h2>
          <p>
            Se não encontrar sua resposta aqui, fale com a equipe do Polo pelos nossos canais de
            contato.
          </p>
        </div>

        <div class="faq-list">
          <details v-for="faq in faqs" :key="faq.question" class="faq-item">
            <summary>
              {{ faq.question }}
              <v-icon class="faq-icon" :icon="mdiChevronDown" size="22" />
            </summary>
            <p>{{ faq.answer }}</p>
          </details>
        </div>
      </div>
    </section>

    <section id="downloads" class="downloads-section">
      <div class="page-container downloads-grid">
        <div>
          <span class="section-tag">Downloads e anexos</span>
          <h2>Documentos da chamada</h2>
          <p>Baixe os documentos necessários para a sua inscrição.</p>

          <div class="registration-note">
            <span aria-hidden="true">i</span>
            <p>
              O credenciamento não garante seleção imediata. Acompanhe nossos canais de comunicação
              para conhecer novos projetos e demandas.
            </p>
          </div>
        </div>

        <div class="downloads-list">
          <template v-for="doc in documents" :key="doc.title">
            <a
              v-if="doc.href"
              class="download-item"
              :href="doc.href"
              target="_blank"
              rel="noopener noreferrer"
            >
              <span class="download-icon"><v-icon :icon="mdiFileDocumentOutline" size="22" /></span>
              <span class="download-copy">
                <strong>{{ doc.title }}</strong>
                <span>{{ doc.description }}</span>
              </span>
              <v-icon class="download-action" :icon="mdiDownload" size="22" />
            </a>
            <div v-else class="download-item is-disabled" aria-disabled="true">
              <span class="download-icon"><v-icon :icon="mdiFileDocumentOutline" size="22" /></span>
              <span class="download-copy">
                <strong>{{ doc.title }}</strong>
                <span>{{ doc.description }}</span>
              </span>
              <span class="soon-badge">Em breve</span>
            </div>
          </template>
        </div>
      </div>
    </section>

    <section class="registration-cta">
      <div class="page-container cta-content">
        <div>
          <span>Faça parte</span>
          <h2>Contribua com a inovação e amplie sua rede de pesquisa</h2>
          <p>
            Cadastre seu perfil e fique disponível para as próximas oportunidades de PD&amp;I do
            Polo de Inovação.
          </p>
        </div>

        <a
          v-if="REGISTRATION_FORM_URL"
          :href="REGISTRATION_FORM_URL"
          target="_blank"
          rel="noopener noreferrer"
        >
          Inscrever-se agora
          <span aria-hidden="true">→</span>
        </a>
        <RouterLink v-else to="/contato">
          Fale conosco
          <span aria-hidden="true">→</span>
        </RouterLink>
      </div>
    </section>
  </main>
</template>

<style scoped>
.registration-page {
  --green: #0e544a;
  --green-hover: #107465;
  --green-soft: #eaf4f2;
  --orange: #e65100;
  --orange-soft: #fff3eb;
  --ink: #1d2927;
  --muted: #5f6d6a;
  --line: #dce5e2;
  --surface: #f6f9f8;
  color: var(--ink);
  overflow: hidden;
}

.page-container {
  width: min(1180px, calc(100% - 48px));
  margin: 0 auto;
}

/* Evita que o header sticky cubra o título ao navegar pelas âncoras */
section[id] {
  scroll-margin-top: 230px;
}

/* ---------- Hero ---------- */
.registration-hero {
  position: relative;
  padding: 88px 0 76px;
  background:
    radial-gradient(circle at 92% 5%, rgba(14, 84, 74, 0.12), transparent 30%),
    linear-gradient(180deg, #ffffff 0%, #f8fbfa 100%);
}

.registration-hero::before {
  position: absolute;
  inset: 0;
  background-image: radial-gradient(rgba(14, 84, 74, 0.12) 1px, transparent 1px);
  background-size: 24px 24px;
  opacity: 0.28;
  content: '';
  pointer-events: none;
  mask-image: linear-gradient(to right, black, transparent 55%);
}

.hero-grid {
  position: relative;
  display: grid;
  grid-template-columns: minmax(0, 1.2fr) minmax(320px, 0.8fr);
  gap: 76px;
  align-items: center;
}

.eyebrow {
  display: inline-flex;
  gap: 9px;
  align-items: center;
  margin-bottom: 24px;
  padding: 7px 12px;
  border: 1px solid rgba(14, 84, 74, 0.24);
  border-radius: 4px;
  background: var(--green-soft);
  color: var(--green);
  font-size: 0.74rem;
  font-weight: 700;
  letter-spacing: 0.055em;
  text-transform: uppercase;
}

.status-dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: var(--green);
  box-shadow: 0 0 0 4px rgba(14, 84, 74, 0.1);
}

.registration-hero h1 {
  max-width: 820px;
  margin: 0 0 24px;
  font-size: clamp(2.35rem, 4.3vw, 4rem);
  font-weight: 800;
  letter-spacing: -0.045em;
  line-height: 1.06;
}

.registration-hero h1 em {
  display: block;
  color: var(--green);
  font-style: normal;
}

.registration-hero p {
  max-width: 700px;
  margin: 0;
  color: var(--muted);
  font-size: 1.08rem;
  line-height: 1.75;
}

.hero-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-top: 32px;
}

.button-primary,
.button-secondary {
  display: inline-flex;
  gap: 10px;
  align-items: center;
  justify-content: center;
  min-height: 48px;
  padding: 0 22px;
  border-radius: 5px;
  font-size: 0.88rem;
  font-weight: 800;
  text-decoration: none;
  transition:
    background-color 0.2s ease,
    border-color 0.2s ease,
    transform 0.2s ease;
}

.button-primary {
  background: var(--orange);
  color: #ffffff;
}

.button-primary:hover {
  background: #c74800;
  transform: translateY(-1px);
}

.button-primary.is-disabled {
  background: #c9d3d0;
  color: #52605d;
  cursor: not-allowed;
}

.button-primary.is-disabled:hover {
  background: #c9d3d0;
  transform: none;
}

.button-secondary {
  border: 1px solid rgba(14, 84, 74, 0.3);
  background: #ffffff;
  color: var(--green);
}

.button-secondary:hover {
  border-color: var(--green);
  background: var(--green-soft);
}

.hero-summary {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  overflow: hidden;
  border: 1px solid var(--line);
  border-radius: 7px;
  background: var(--line);
  box-shadow: 0 20px 50px rgba(20, 58, 51, 0.1);
  gap: 1px;
}

.hero-summary span {
  display: grid;
  min-height: 96px;
  padding: 14px;
  place-items: center;
  background: rgba(255, 255, 255, 0.9);
  color: var(--green);
  font-size: 0.73rem;
  font-weight: 800;
  letter-spacing: 0.05em;
  text-align: center;
  text-transform: uppercase;
}

/* ---------- Barra de âncoras ---------- */
.anchor-bar {
  border-top: 1px solid var(--line);
  border-bottom: 1px solid var(--line);
  background: #ffffff;
}

.anchor-list {
  display: flex;
  overflow-x: auto;
  scrollbar-width: none;
}

.anchor-list::-webkit-scrollbar {
  display: none;
}

.anchor-list a {
  display: inline-flex;
  flex: 0 0 auto;
  min-height: 52px;
  padding: 0 18px;
  border-bottom: 3px solid transparent;
  align-items: center;
  color: #33413e;
  font-size: 0.77rem;
  font-weight: 750;
  letter-spacing: 0.015em;
  text-decoration: none;
  transition:
    border-color 0.2s ease,
    color 0.2s ease;
}

.anchor-list a:first-child {
  padding-left: 0;
}

.anchor-list a:hover {
  border-bottom-color: var(--orange);
  color: var(--green);
}

/* ---------- Estrutura comum ---------- */
.about-section,
.steps-section,
.faq-section {
  padding: 92px 0;
  background: #ffffff;
}

.requirements-section,
.documentation-section,
.downloads-section {
  padding: 92px 0;
  background: var(--surface);
}

.section-heading {
  max-width: 720px;
  margin-bottom: 48px;
}

.section-tag {
  display: block;
  margin-bottom: 12px;
  color: var(--orange);
  font-size: 0.75rem;
  font-weight: 800;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

.section-heading h2,
.downloads-grid h2 {
  margin: 0 0 14px;
  font-size: clamp(1.9rem, 3.2vw, 2.65rem);
  font-weight: 800;
  letter-spacing: -0.025em;
  line-height: 1.15;
}

.section-heading p,
.downloads-grid > div > p {
  margin: 0;
  color: var(--muted);
  font-size: 1rem;
  line-height: 1.7;
}

.card-number {
  display: block;
  margin-bottom: 26px;
  color: var(--orange);
  font-size: 0.75rem;
  font-weight: 800;
  letter-spacing: 0.08em;
}

.card-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 7px;
}

.card-tags span {
  padding: 6px 9px;
  border-radius: 3px;
  background: var(--green-soft);
  color: var(--green);
  font-size: 0.66rem;
  font-weight: 800;
  text-transform: uppercase;
}

/* ---------- Sobre ---------- */
.cards-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  overflow: hidden;
  border: 1px solid var(--line);
  border-radius: 7px;
  background: var(--line);
  gap: 1px;
}

.info-card {
  display: flex;
  min-height: 300px;
  padding: 30px 28px;
  flex-direction: column;
  background: #ffffff;
}

.info-card h3,
.step-card h3 {
  margin: 0 0 12px;
  font-size: 1.15rem;
}

.info-card > p,
.step-card > p {
  margin: 0;
  color: var(--muted);
  font-size: 0.88rem;
  line-height: 1.7;
}

.info-card .card-tags {
  margin-top: auto;
  padding-top: 24px;
}

/* ---------- Requisitos ---------- */
.requirements-grid {
  display: grid;
  grid-template-columns: 1.2fr 0.8fr;
  gap: 40px;
  align-items: start;
}

.requirements-section .section-heading {
  margin-bottom: 32px;
}

.requirements-box {
  padding: 28px 32px;
  border: 1px solid var(--line);
  border-left: 4px solid var(--green);
  border-radius: 7px;
  background: #ffffff;
}

.requirements-box h3,
.areas-box h3 {
  margin: 0 0 18px;
  font-size: 1.1rem;
}

.requirements-box ul {
  display: grid;
  gap: 12px;
  margin: 0;
  padding-left: 22px;
  color: var(--muted);
  font-size: 0.9rem;
  line-height: 1.65;
}

.requirements-box strong {
  color: var(--ink);
}

.requirements-box > p {
  margin: 20px 0 0;
  padding-top: 18px;
  border-top: 1px solid var(--line);
  color: var(--green);
  font-size: 0.88rem;
  font-weight: 700;
  line-height: 1.65;
}

.areas-box {
  padding: 28px 28px 32px;
  border: 1px solid var(--line);
  border-radius: 7px;
  background: #ffffff;
  box-shadow: 0 12px 35px rgba(25, 64, 57, 0.06);
}

.areas-box > p {
  margin: 0 0 18px;
  color: var(--muted);
  font-size: 0.88rem;
  line-height: 1.65;
}

/* ---------- Etapas ---------- */
.steps-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  overflow: hidden;
  margin: 0;
  padding: 0;
  border: 1px solid var(--line);
  border-radius: 7px;
  background: var(--line);
  list-style: none;
  gap: 1px;
}

.step-card {
  min-height: 240px;
  padding: 30px 26px;
  background: #ffffff;
}

/* ---------- Documentação ---------- */
.documentation-section .section-heading {
  margin-bottom: 36px;
}

.documentation-list {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}

.doc-item {
  display: flex;
  gap: 18px;
  padding: 26px;
  border: 1px solid var(--line);
  border-radius: 7px;
  background: #ffffff;
  box-shadow: 0 12px 35px rgba(25, 64, 57, 0.06);
}

.doc-index {
  display: grid;
  flex: 0 0 auto;
  width: 36px;
  height: 36px;
  border-radius: 50%;
  place-items: center;
  background: var(--green);
  color: #ffffff;
  font-size: 0.85rem;
  font-weight: 800;
}

.doc-item h3 {
  margin: 4px 0 8px;
  font-size: 1rem;
}

.doc-item p {
  margin: 0;
  color: var(--muted);
  font-size: 0.86rem;
  line-height: 1.65;
}

/* ---------- FAQ ---------- */
.faq-grid {
  display: grid;
  grid-template-columns: minmax(280px, 0.7fr) 1.3fr;
  gap: 72px;
  align-items: start;
}

.faq-grid .section-heading {
  margin-bottom: 0;
}

.faq-list {
  display: grid;
  gap: 12px;
}

.faq-item {
  border: 1px solid var(--line);
  border-radius: 7px;
  background: #ffffff;
}

.faq-item summary {
  display: flex;
  gap: 16px;
  align-items: center;
  justify-content: space-between;
  padding: 20px 22px;
  color: var(--ink);
  cursor: pointer;
  font-size: 0.95rem;
  font-weight: 750;
  line-height: 1.45;
  list-style: none;
}

.faq-item summary::-webkit-details-marker {
  display: none;
}

.faq-item summary:focus-visible {
  outline: 2px solid var(--green);
  outline-offset: 2px;
  border-radius: 7px;
}

.faq-icon {
  flex: 0 0 auto;
  color: var(--green);
  transition: transform 0.2s ease;
}

.faq-item[open] {
  border-color: rgba(14, 84, 74, 0.34);
}

.faq-item[open] .faq-icon {
  transform: rotate(180deg);
}

.faq-item p {
  margin: 0;
  padding: 0 22px 22px;
  color: var(--muted);
  font-size: 0.9rem;
  line-height: 1.7;
}

/* ---------- Downloads ---------- */
.downloads-section {
  border-top: 1px solid var(--line);
  border-bottom: 1px solid var(--line);
}

.downloads-grid {
  display: grid;
  grid-template-columns: minmax(300px, 0.8fr) 1.2fr;
  gap: 80px;
  align-items: start;
}

.registration-note {
  display: flex;
  gap: 12px;
  margin-top: 30px;
  padding: 15px 16px;
  border: 1px solid rgba(230, 81, 0, 0.15);
  border-radius: 5px;
  background: var(--orange-soft);
}

.registration-note > span {
  display: grid;
  flex: 0 0 auto;
  width: 22px;
  height: 22px;
  border-radius: 50%;
  place-items: center;
  background: var(--orange);
  color: #ffffff;
  font-size: 0.7rem;
  font-weight: 800;
}

.registration-note p {
  margin: 0;
  color: #744526;
  font-size: 0.76rem;
  line-height: 1.55;
}

.downloads-list {
  display: grid;
  gap: 16px;
}

.download-item {
  display: grid;
  grid-template-columns: 52px 1fr auto;
  gap: 18px;
  align-items: center;
  min-height: 96px;
  padding: 20px 24px;
  border: 1px solid var(--line);
  border-radius: 7px;
  background: #ffffff;
  color: var(--ink);
  text-decoration: none;
  box-shadow: 0 12px 35px rgba(25, 64, 57, 0.06);
  transition:
    border-color 0.2s ease,
    box-shadow 0.2s ease,
    transform 0.2s ease;
}

a.download-item:hover {
  border-color: rgba(14, 84, 74, 0.34);
  box-shadow: 0 18px 42px rgba(25, 64, 57, 0.11);
  transform: translateY(-2px);
}

.download-item.is-disabled {
  box-shadow: none;
  opacity: 0.75;
}

.download-icon {
  display: grid;
  width: 52px;
  height: 52px;
  border-radius: 5px;
  place-items: center;
  background: var(--green-soft);
  color: var(--green);
}

.download-copy,
.download-copy strong,
.download-copy span {
  display: block;
}

.download-copy strong {
  margin-bottom: 5px;
  font-size: 0.95rem;
  line-height: 1.4;
}

.download-copy span {
  color: var(--muted);
  font-size: 0.78rem;
}

.download-action {
  color: var(--green);
}

.soon-badge {
  padding: 6px 9px;
  border-radius: 3px;
  background: var(--orange-soft);
  color: var(--orange);
  font-size: 0.66rem;
  font-weight: 800;
  text-transform: uppercase;
}

/* ---------- CTA ---------- */
.registration-cta {
  padding: 72px 0;
  background: var(--green);
  color: #ffffff;
}

.cta-content {
  display: flex;
  gap: 60px;
  align-items: center;
  justify-content: space-between;
}

.cta-content > div {
  max-width: 720px;
}

.cta-content > div > span {
  display: block;
  margin-bottom: 10px;
  color: #ffb17f;
  font-size: 0.72rem;
  font-weight: 800;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

.cta-content h2 {
  margin: 0 0 14px;
  font-size: clamp(1.8rem, 3vw, 2.5rem);
  line-height: 1.18;
}

.cta-content p {
  margin: 0;
  color: rgba(255, 255, 255, 0.76);
  line-height: 1.7;
}

.cta-content > a {
  display: inline-flex;
  flex: 0 0 auto;
  gap: 12px;
  align-items: center;
  justify-content: center;
  min-height: 48px;
  padding: 0 22px;
  border-radius: 5px;
  background: #ffffff;
  color: var(--green);
  font-size: 0.88rem;
  font-weight: 800;
  text-decoration: none;
  transition: transform 0.2s ease;
}

.cta-content > a:hover {
  transform: translateY(-2px);
}

/* ---------- Responsivo ---------- */
@media (max-width: 1000px) {
  .steps-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .documentation-list {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 959px) {
  section[id] {
    scroll-margin-top: 150px;
  }
}

@media (max-width: 900px) {
  .hero-grid,
  .downloads-grid,
  .faq-grid,
  .requirements-grid {
    grid-template-columns: 1fr;
    gap: 44px;
  }

  .hero-summary {
    max-width: 560px;
  }

  .cards-grid {
    grid-template-columns: 1fr;
  }

  .info-card {
    min-height: auto;
  }

  .faq-grid .section-heading {
    margin-bottom: 0;
  }
}

@media (max-width: 600px) {
  .page-container {
    width: min(100% - 32px, 1180px);
  }

  .registration-hero {
    padding: 52px 0;
  }

  .registration-hero::before {
    display: none;
  }

  .registration-hero h1 {
    font-size: 2.25rem;
  }

  .hero-actions > * {
    width: 100%;
  }

  .about-section,
  .steps-section,
  .faq-section,
  .requirements-section,
  .documentation-section,
  .downloads-section {
    padding: 68px 0;
  }

  .steps-grid {
    grid-template-columns: 1fr;
  }

  .step-card {
    min-height: auto;
  }

  .requirements-box {
    padding: 23px 20px;
  }

  .download-item {
    grid-template-columns: 44px 1fr;
    padding: 18px;
  }

  .download-item > :last-child {
    grid-column: 2;
    justify-self: start;
  }

  .download-icon {
    width: 44px;
    height: 44px;
  }

  .cta-content {
    align-items: flex-start;
    flex-direction: column;
    gap: 28px;
  }

  .cta-content > a {
    width: 100%;
  }
}

@media (prefers-reduced-motion: reduce) {
  .button-primary,
  .anchor-list a,
  .faq-icon,
  .download-item,
  .cta-content > a {
    transition: none;
  }
}
</style>
