<script setup lang="ts">
import FormLinksButtonComponent from '@/components/FormLinksButtonComponent.vue'

interface Vacancy {
  id: number
  title: string
  image: string
  requirements?: string
  objective?: string
  profile?: string
  responsibilities?: string[]
  formLink?: string
}

const profiles = [
  {
    number: '01',
    title: 'Estudantes',
    description:
      'Vivencie projetos de pesquisa aplicada, desenvolva competências técnicas e aproxime sua formação dos desafios reais da indústria.',
    tags: ['Estágios', 'Bolsas', 'Projetos'],
  },
  {
    number: '02',
    title: 'Pesquisadores',
    description:
      'Colabore com uma equipe multidisciplinar em iniciativas de PD&I voltadas a tecnologias e processos para o setor mineral.',
    tags: ['Pesquisa', 'Inovação', 'Cooperação'],
  },
  {
    number: '03',
    title: 'Profissionais e empresas',
    description:
      'Conecte conhecimento, experiência e demandas do setor produtivo ao ecossistema de inovação do Polo do IFRN.',
    tags: ['Parcerias', 'Projetos', 'Indústria'],
  },
]

const vacancies: Vacancy[] = [
  // {
  //   id: 1,
  //   title: 'Auxiliar de Preparação de Amostras Minerais',
  //   image: '/images/opportunities/imagem-2.avif',
  //   objective:
  //     'Atuar nas atividades de recebimento, identificação, preparação física e beneficiamento de amostras minerais, prestando suporte às atividades laboratoriais e aos projetos de pesquisa, desenvolvimento e inovação do CT Mineral.',
  //   profile:
  //     'Candidato com atenção, concentração, responsabilidade, organização e seriedade na execução de atividades operacionais. Deve apresentar disposição para atividades práticas, capacidade de seguir procedimentos técnicos e cuidado com a identificação, integridade e rastreabilidade das amostras.',
  //   responsibilities: [
  //     'Recebimento, conferência, identificação e catalogação de amostras minerais;',
  //     'Registro, pesagem, etiquetagem e organização de amostras;',
  //     'Realização de processos de britagem e moagem;',
  //     'Homogeneização e quarteamento de amostras;',
  //     'Classificação granulométrica por peneiramento;',
  //     'Preparação de amostras para ensaios e análises laboratoriais;',
  //     'Apoio aos processos de concentração de minérios por via úmida e via seca;',
  //     'Operação, limpeza e conservação de equipamentos de preparação de amostras;',
  //     'Organização do ambiente de trabalho e controle de materiais;',
  //     'Cumprimento dos procedimentos operacionais e das normas de segurança laboratorial.',
  //   ],
  //   formLink: 'https://forms.gle/t99kFPY5gLvta3xt9',
  // },
  // {
  //   id: 2,
  //   title: 'Auxiliar de Análises de Minérios',
  //   image: '/images/opportunities/imagem-6.avif',
  //   objective:
  //     'Auxiliar na execução de atividades laboratoriais relacionadas à preparação química de amostras minerais, organização de insumos e apoio aos ensaios analíticos físicos e químicos realizados no CT Mineral.',
  //   profile:
  //     'Candidato com elevado nível de atenção, concentração, organização, responsabilidade e rigor na execução de procedimentos laboratoriais. Deve demonstrar cuidado no manuseio de amostras, reagentes químicos, vidrarias e equipamentos, além de comprometimento com a qualidade e confiabilidade dos resultados.',
  //   responsibilities: [
  //     'Pesagem e identificação de amostras e materiais;',
  //     'Preenchimento e atualização de planilhas de controle laboratorial;',
  //     'Organização, controle e acompanhamento do estoque de reagentes, padrões e insumos;',
  //     'Apoio aos processos de fusão e abertura química de amostras;',
  //     'Manipulação, limpeza e organização de vidrarias e materiais laboratoriais;',
  //     'Apoio na preparação de soluções, padrões e reagentes;',
  //     'Manuseio de produtos químicos, observando os procedimentos de segurança;',
  //     'Auxílio na execução de ensaios analíticos químicos e físicos;',
  //     'Apoio às análises realizadas por técnicas como Fluorescência de Raios X (FRX), Difração de Raios X (DRX) e Espectrometria de Emissão Óptica com Plasma Indutivamente Acoplado (ICP-OES), entre outras;',
  //     'Registro e organização de informações e resultados analíticos;',
  //     'Limpeza, conservação e organização dos equipamentos e ambientes laboratoriais;',
  //     'Cumprimento dos procedimentos operacionais e protocolos de segurança química.',
  //   ],
  //   formLink: 'https://forms.gle/RGoGMWA6UjcVRDmg8',
  // },
  // {
  //   id: 3,
  //   title: 'Auxiliar de Processos Metalúrgicos',
  //   image: '/images/opportunities/imagem-1.avif',
  //   objective:
  //     'Atuar no apoio às atividades de desenvolvimento, execução e acompanhamento de processos metalúrgicos e hidrometalúrgicos, envolvendo preparação de amostras, ensaios experimentais, operação de equipamentos e controle de parâmetros de processo.',
  //   profile:
  //     'Candidato com perfil técnico-operacional, organização, atenção, concentração e responsabilidade. Deve apresentar interesse por processos de transformação e recuperação de metais, facilidade para seguir procedimentos experimentais e capacidade de registrar e acompanhar parâmetros técnicos.',
  //   responsibilities: [
  //     'Recebimento e manipulação de amostras minerais e materiais em processamento;',
  //     'Realização de classificação granulométrica, homogeneização e quarteamento;',
  //     'Apoio à preparação de amostras para ensaios metalúrgicos;',
  //     'Auxílio na execução de processos químicos e hidrometalúrgicos;',
  //     'Preparação e manipulação de soluções e reagentes utilizados nos ensaios;',
  //     'Apoio à realização de testes de lixiviação, extração e recuperação de metais;',
  //     'Operação e acompanhamento de equipamentos e sistemas utilizados nos processos metalúrgicos;',
  //     'Monitoramento e registro de parâmetros operacionais dos ensaios;',
  //     'Controle de variáveis experimentais, como temperatura, tempo, concentração, pH e outras condições de processo;',
  //     'Organização de planilhas, registros e dados experimentais;',
  //     'Apoio à avaliação e acompanhamento dos resultados dos testes;',
  //     'Organização, limpeza e conservação dos equipamentos e ambientes de trabalho;',
  //     'Cumprimento dos procedimentos técnicos e normas de segurança.',
  //   ],
  //   formLink: 'https://forms.gle/n7j97Er7dz1WFBe86',
  // },
  // {
  //   id: 4,
  //   title: 'Auxiliar de Dados, Planejamento e Inteligência de Informações',
  //   image: '/images/opportunities/imagem-5.avif',
  //   objective:
  //     'Atuar na organização, sistematização, análise e visualização de dados e informações institucionais, técnicas, administrativas e operacionais, contribuindo para o planejamento, acompanhamento de projetos, gestão de indicadores e apoio à tomada de decisões do CT Mineral.',
  //   profile:
  //     'Candidato com raciocínio lógico e analítico, organização, atenção aos detalhes, facilidade com ferramentas digitais e capacidade de transformar dados em informações estruturadas e compreensíveis. Deve apresentar interesse por planejamento, gestão, tecnologia da informação e análise de indicadores.',
  //   responsibilities: [
  //     'Organizar, consolidar e atualizar bases de dados institucionais e operacionais;',
  //     'Elaborar e gerenciar planilhas eletrônicas e bancos de dados;',
  //     'Desenvolver painéis de acompanhamento (dashboards) e ferramentas de visualização de informações;',
  //     'Construir gráficos, tabelas e relatórios gerenciais;',
  //     'Criar e acompanhar indicadores de desempenho (KPIs);',
  //     'Monitorar metas, cronogramas, entregas e resultados de projetos;',
  //     'Apoiar o planejamento e o acompanhamento das atividades dos setores do CT Mineral;',
  //     'Sistematizar informações sobre projetos, contratos, serviços, equipamentos e atividades institucionais;',
  //     'Desenvolver ferramentas para acompanhamento de demandas, processos e produtividade;',
  //     'Realizar levantamento, organização e tratamento de dados;',
  //     'Apoiar a elaboração de relatórios técnicos, gerenciais e institucionais;',
  //     'Auxiliar na construção de apresentações e materiais para reuniões e prestação de contas;',
  //     'Contribuir para a melhoria dos fluxos de informação e dos processos de gestão;',
  //     'Apoiar a implantação e utilização de ferramentas digitais de monitoramento e gestão.',
  //   ],
  //   formLink: 'https://forms.gle/wMQ2hw533CwuB73t8',
  // },
  // {
  //   id: 5,
  //   title: 'Auxiliar de Tecnologia da Informação (TI)',
  //   image: '/images/opportunities/imagem-4.avif',
  //   objective:
  //     'Prestar suporte técnico aos usuários e à infraestrutura de tecnologia da informação do CT Mineral, auxiliando na manutenção de computadores, equipamentos, redes e sistemas, além do atendimento e acompanhamento de chamados técnicos.',
  //   profile:
  //     'Candidato com interesse e conhecimentos em tecnologia da informação, raciocínio lógico, capacidade de resolução de problemas, organização, atenção e boa comunicação. Deve apresentar iniciativa, disposição para atendimento aos usuários e facilidade para identificar e solucionar problemas técnicos.',
  //   responsibilities: [
  //     'Atendimento e suporte técnico aos usuários, presencialmente e por meio de chamados;',
  //     'Instalação, configuração e manutenção de computadores e notebooks;',
  //     'Instalação e atualização de sistemas operacionais e softwares;',
  //     'Diagnóstico e resolução de problemas de hardware e software;',
  //     'Manutenção preventiva e corretiva de equipamentos de informática;',
  //     'Apoio à instalação, configuração e manutenção de impressoras e periféricos;',
  //     'Suporte à infraestrutura de redes de computadores e conectividade;',
  //     'Apoio à organização, identificação e manutenção da rede lógica e cabeamento estruturado;',
  //     'Configuração e acompanhamento de equipamentos de rede, como roteadores, switches e pontos de acesso;',
  //     'Verificação e manutenção de nobreaks e equipamentos de proteção elétrica relacionados à infraestrutura de TI;',
  //     'Apoio à configuração de sistemas de videoconferência e equipamentos multimídia;',
  //     'Controle e inventário dos equipamentos de tecnologia da informação;',
  //     'Registro, acompanhamento e atualização de chamados técnicos;',
  //     'Apoio à implantação de melhorias na infraestrutura de TI;',
  //     'Orientação aos usuários quanto ao uso adequado dos recursos tecnológicos;',
  //     'Apoio às rotinas de backup, segurança da informação e organização dos recursos computacionais.',
  //   ],
  //   formLink: 'https://forms.gle/jZwkwtdPtregtMmn8',
  // },
  // {
  //   id: 6,
  //   title: 'Auxiliar de Comunicação Institucional e Multimídia',
  //   image: '/images/opportunities/imagem-3.avif',
  //   objective:
  //     'Atuar no apoio às atividades de comunicação institucional, produção de conteúdo, design, divulgação científica e tecnológica, relacionamento com o público e organização de eventos e atividades institucionais do Polo de Inovação e do CT Mineral.',
  //   profile:
  //     'Candidato criativo, comunicativo, organizado e proativo, com facilidade para produção de conteúdo, comunicação visual e relacionamento interpessoal. Deve apresentar boa capacidade de escrita, desenvoltura para interação com diferentes públicos e interesse em divulgar atividades de pesquisa, inovação, tecnologia e desenvolvimento institucional.',
  //   responsibilities: [
  //     'Produção de conteúdos para divulgação das atividades, projetos e serviços do CT Mineral;',
  //     'Criação e desenvolvimento de peças gráficas, materiais institucionais e apresentações;',
  //     'Desenvolvimento e manutenção de identidade visual de projetos, campanhas e eventos;',
  //     'Produção, edição e tratamento de fotografias e vídeos;',
  //     'Criação de conteúdos audiovisuais para redes sociais e plataformas digitais;',
  //     'Planejamento, organização e atualização do calendário de publicações;',
  //     'Gestão e apoio à alimentação dos canais institucionais de comunicação e redes sociais;',
  //     'Elaboração de textos, notícias, chamadas, informativos e materiais de divulgação;',
  //     'Apoio à divulgação científica e tecnológica, traduzindo informações técnicas para linguagem acessível;',
  //     'Registro fotográfico e audiovisual de reuniões, visitas técnicas, eventos e atividades de campo;',
  //     'Recepção e orientação de visitantes, representantes de instituições, empresas e parceiros;',
  //     'Apoio à organização de agendas, reuniões, visitas institucionais e eventos;',
  //     'Desenvolvimento de materiais de apresentação institucional e divulgação de resultados;',
  //     'Apoio à organização de campanhas, ações de relacionamento e atividades de comunicação interna;',
  //     'Organização e atualização do banco de imagens, vídeos e materiais institucionais.',
  //   ],
  //   formLink: 'https://forms.gle/4XvwWMp8AhNF5G67A',
  // },
]
</script>

<template>
  <main class="opportunities-page">
    <section class="opportunities-hero">
      <div class="page-container hero-grid">
        <div>
          <span class="eyebrow">
            <span class="status-dot" aria-hidden="true"></span>
            Faça parte do Polo de Inovação
          </span>
          <h1>Talento e conhecimento para construir <em>o futuro da mineração.</em></h1>
          <p>
            O CT Mineral busca estudantes, pesquisadores e profissionais interessados em participar
            de projetos de Pesquisa, Desenvolvimento e Inovação.
          </p>
        </div>

        <div class="hero-summary" aria-label="Tipos de oportunidades">
          <span>Estágios</span>
          <span>Bolsas</span>
          <span>Pesquisa</span>
          <span>Projetos</span>
          <span>Parcerias</span>
          <span>Empregos</span>
        </div>
      </div>
    </section>

    <section class="call-banner" aria-labelledby="call-banner-heading">
      <div class="page-container call-banner-content">
        <div>
          <span class="section-tag">Chamada pública · Fluxo contínuo</span>
          <h2 id="call-banner-heading">Banco de Pesquisadores para servidores do IFRN</h2>
          <p>
            Servidores de todas as áreas e campi podem se credenciar para atuar em projetos de
            PD&amp;I do Polo de Inovação.
          </p>
        </div>
        <RouterLink to="/oportunidades/credenciamento-pesquisadores">
          Saiba mais
          <span aria-hidden="true">→</span>
        </RouterLink>
      </div>
    </section>

    <section class="profiles-section">
      <div class="page-container">
        <div class="section-heading">
          <span class="section-tag">Quem pode participar</span>
          <h2>Encontre seu lugar em nosso ecossistema de inovação</h2>
          <p>
            Participe de experiências práticas, contribua para o avanço da ciência e desenvolva suas
            competências em um ambiente colaborativo.
          </p>
        </div>

        <div class="profiles-grid">
          <article v-for="profile in profiles" :key="profile.number" class="profile-card">
            <span class="profile-number">{{ profile.number }}</span>
            <h3>{{ profile.title }}</h3>
            <p>{{ profile.description }}</p>
            <div class="profile-tags">
              <span v-for="tag in profile.tags" :key="tag">{{ tag }}</span>
            </div>
          </article>
        </div>
      </div>
    </section>

    <section class="vacancies-section" aria-labelledby="vacancies-heading">
      <div class="page-container">
        <div class="section-heading">
          <h2 id="vacancies-heading">Oportunidades abertas</h2>
          <p>
            As condições abaixo são aplicáveis a todos os perfis profissionais deste processo
            seletivo.
          </p>
        </div>

        <div class="vacancy-conditions">
          <h3>Condições gerais das vagas</h3>
          <ul>
            <li>
              <strong>Vínculo obrigatório:</strong> ser estudante regularmente matriculado em
              qualquer instituição de ensino, pública ou privada.
            </li>
            <li><strong>Carga horária:</strong> 20 horas semanais.</li>
            <li><strong>Jornada diária:</strong> 4 horas por dia, de segunda a sexta-feira.</li>
            <li><strong>Valor da bolsa:</strong> R$ 1.400,00 mensais.</li>
            <li>
              <strong>Disponibilidade:</strong> cumprir a jornada estabelecida e as atividades
              relacionadas ao perfil da vaga.
            </li>
            <li>
              <strong>Local de atuação:</strong> Polo de Inovação do IFRN – CT Mineral, em Currais
              Novos/RN, podendo haver atividades externas, visitas técnicas e atividades de campo
              conforme as necessidades da função.
            </li>
          </ul>
          <p>
            A participação no processo seletivo está condicionada à comprovação de vínculo
            estudantil ativo em instituição de ensino, independentemente de ser o IFRN ou outra
            instituição.
          </p>
        </div>

        <div v-if="vacancies.length" class="vacancies-list">
          <article v-for="vacancy in vacancies" :key="vacancy.id" class="vacancy-card">
            <img
              class="vacancy-image"
              :src="vacancy.image"
              :alt="`Ilustração da vaga: ${vacancy.title}`"
              loading="lazy"
              decoding="async"
            />
            <div class="vacancy-content">
              <h3>{{ vacancy.title }}</h3>
              <div v-if="vacancy.objective" class="vacancy-detail">
                <h4>Objetivo da função</h4>
                <p>{{ vacancy.objective }}</p>
              </div>
              <div v-if="vacancy.profile" class="vacancy-detail">
                <h4>Perfil desejado</h4>
                <p>{{ vacancy.profile }}</p>
              </div>
              <div v-if="vacancy.responsibilities?.length" class="vacancy-detail">
                <h4>Principais atribuições</h4>
                <ul>
                  <li
                    v-for="(responsibility, index) in vacancy.responsibilities"
                    :key="`${vacancy.id}-${index}`"
                  >
                    {{ responsibility }}
                  </li>
                </ul>
              </div>
              <p v-if="vacancy.requirements">{{ vacancy.requirements }}</p>
              <a
                v-if="vacancy.formLink"
                :href="vacancy.formLink"
                target="_blank"
                rel="noopener noreferrer"
              >
                Inscreva-se
                <span aria-hidden="true">→</span>
              </a>
            </div>
          </article>
        </div>

        <p v-else class="vacancies-empty">
          No momento, não há vagas abertas. Novas oportunidades serão divulgadas nesta página.
        </p>
      </div>
    </section>

    <section class="registration-section">
      <div class="page-container registration-grid">
        <div>
          <span class="section-tag">Cadastre seu interesse</span>
          <h2>Comece sua jornada com o CT Mineral</h2>
          <p>
            Preencha o formulário correspondente ao seu perfil. Seus dados ficarão disponíveis para
            futuras oportunidades compatíveis com sua formação e área de atuação.
          </p>

          <div class="registration-note">
            <span aria-hidden="true">i</span>
            <p>
              O cadastro não garante seleção imediata. Acompanhe também nossos canais de comunicação
              para conhecer novos processos e chamadas.
            </p>
          </div>
        </div>

        <div class="forms-list">
          <FormLinksButtonComponent
            label="Para estudantes"
            description="Formulário de Inscrição para Estudantes"
            link="https://docs.google.com/forms/d/e/1FAIpQLSfRld06yrqNW8Lo460M6JTEfqlLsT7Sk2-lg-141u0eKOht-g/viewform"
          />
          <FormLinksButtonComponent
            label="Para pesquisadores"
            description="Formulário de Inscrição para Pesquisadores"
            link="https://docs.google.com/forms/d/e/1FAIpQLSflb5Wu7NIxwqe98fPBfOACsFsxBhVFmemRQbAIQ1YWyKIL1A/viewform"
          />
        </div>
      </div>
    </section>

    <section class="opportunities-cta">
      <div class="page-container cta-content">
        <div>
          <span>Outras formas de colaboração</span>
          <h2>Quer desenvolver uma parceria com o Polo de Inovação?</h2>
          <p>
            Fale com nossa equipe para apresentar uma proposta, projeto ou oportunidade de
            cooperação.
          </p>
        </div>
        <RouterLink to="/contato">
          Entrar em contato
          <span aria-hidden="true">→</span>
        </RouterLink>
      </div>
    </section>
  </main>
</template>

<style scoped>
.opportunities-page {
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

.opportunities-hero {
  position: relative;
  padding: 88px 0 76px;
  background:
    radial-gradient(circle at 92% 5%, rgba(14, 84, 74, 0.12), transparent 30%),
    linear-gradient(180deg, #ffffff 0%, #f8fbfa 100%);
}

.opportunities-hero::before {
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

.opportunities-hero h1 {
  max-width: 820px;
  margin: 0 0 24px;
  font-size: clamp(2.35rem, 4.3vw, 4rem);
  font-weight: 800;
  letter-spacing: -0.045em;
  line-height: 1.06;
}

.opportunities-hero h1 em {
  display: block;
  color: var(--green);
  font-style: normal;
}

.opportunities-hero p {
  max-width: 700px;
  margin: 0;
  color: var(--muted);
  font-size: 1.08rem;
  line-height: 1.75;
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
  min-height: 78px;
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

.call-banner {
  padding: 40px 0;
  border-top: 1px solid var(--line);
  border-bottom: 1px solid rgba(230, 81, 0, 0.15);
  background: var(--orange-soft);
}

.call-banner-content {
  display: flex;
  gap: 48px;
  align-items: center;
  justify-content: space-between;
}

.call-banner-content > div {
  max-width: 720px;
}

.call-banner h2 {
  margin: 0 0 8px;
  font-size: clamp(1.4rem, 2.4vw, 1.9rem);
  font-weight: 800;
  letter-spacing: -0.02em;
  line-height: 1.2;
}

.call-banner p {
  margin: 0;
  color: var(--muted);
  font-size: 0.95rem;
  line-height: 1.65;
}

.call-banner-content > a {
  display: inline-flex;
  flex: 0 0 auto;
  gap: 10px;
  align-items: center;
  min-height: 48px;
  padding: 0 22px;
  border-radius: 5px;
  background: var(--orange);
  color: #ffffff;
  font-size: 0.88rem;
  font-weight: 800;
  text-decoration: none;
  transition: background-color 0.2s ease;
}

.call-banner-content > a:hover {
  background: #c74800;
}

.profiles-section {
  padding: 92px 0;
  background: #ffffff;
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
.registration-grid h2 {
  margin: 0 0 14px;
  font-size: clamp(1.9rem, 3.2vw, 2.65rem);
  font-weight: 800;
  letter-spacing: -0.025em;
  line-height: 1.15;
}

.section-heading p,
.registration-grid > div > p {
  margin: 0;
  color: var(--muted);
  font-size: 1rem;
  line-height: 1.7;
}

.profiles-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  overflow: hidden;
  border: 1px solid var(--line);
  border-radius: 7px;
  background: var(--line);
  gap: 1px;
}

.profile-card {
  display: flex;
  min-height: 300px;
  padding: 30px 28px;
  flex-direction: column;
  background: #ffffff;
}

.profile-number {
  margin-bottom: 26px;
  color: var(--orange);
  font-size: 0.75rem;
  font-weight: 800;
  letter-spacing: 0.08em;
}

.profile-card h3 {
  margin: 0 0 12px;
  font-size: 1.15rem;
}

.profile-card > p {
  margin: 0;
  color: var(--muted);
  font-size: 0.88rem;
  line-height: 1.7;
}

.profile-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 7px;
  margin-top: auto;
  padding-top: 24px;
}

.profile-tags span {
  padding: 6px 9px;
  border-radius: 3px;
  background: var(--green-soft);
  color: var(--green);
  font-size: 0.66rem;
  font-weight: 800;
  text-transform: uppercase;
}

.vacancies-section {
  padding: 92px 0;
  background: var(--surface);
}

.vacancies-section .section-heading {
  margin-bottom: 36px;
}

.vacancy-conditions {
  margin-bottom: 32px;
  padding: 28px 32px;
  border: 1px solid var(--line);
  border-left: 4px solid var(--green);
  border-radius: 7px;
  background: #ffffff;
}

.vacancy-conditions h3 {
  margin: 0 0 18px;
  font-size: 1.1rem;
}

.vacancy-conditions ul {
  display: grid;
  gap: 12px;
  margin: 0;
  padding-left: 22px;
  color: var(--muted);
  font-size: 0.9rem;
  line-height: 1.65;
}

.vacancy-conditions strong {
  color: var(--ink);
}

.vacancy-conditions p {
  margin: 20px 0 0;
  padding-top: 18px;
  border-top: 1px solid var(--line);
  color: var(--green);
  font-size: 0.88rem;
  font-weight: 700;
  line-height: 1.65;
}

.vacancies-list {
  display: grid;
  gap: 20px;
}

.vacancy-card {
  display: grid;
  overflow: hidden;
  grid-template-columns: minmax(250px, 0.72fr) 1.28fr;
  border: 1px solid var(--line);
  border-radius: 7px;
  background: #ffffff;
  box-shadow: 0 12px 35px rgba(25, 64, 57, 0.06);
}

.vacancy-image {
  width: 100%;
  height: 100%;
  min-height: 300px;
  object-fit: cover;
  background: var(--green-soft);
}

.vacancy-content {
  display: flex;
  padding: 32px 34px;
  flex-direction: column;
  align-items: flex-start;
}

.vacancy-content h3 {
  margin: 0 0 20px;
  font-size: clamp(1.2rem, 2vw, 1.55rem);
  letter-spacing: -0.015em;
  line-height: 1.3;
}

.vacancy-detail + .vacancy-detail {
  margin-top: 20px;
}

.vacancy-detail h4 {
  margin: 0 0 7px;
  color: var(--green);
  font-size: 0.76rem;
  font-weight: 800;
  letter-spacing: 0.06em;
  text-transform: uppercase;
}

.vacancy-content p {
  margin: 0;
  color: var(--muted);
  font-size: 0.92rem;
  line-height: 1.78;
  white-space: pre-line;
}

.vacancy-detail ul {
  display: grid;
  gap: 8px;
  margin: 0;
  padding-left: 20px;
  color: var(--muted);
  font-size: 0.9rem;
  line-height: 1.65;
}

.vacancy-content a {
  display: inline-flex;
  gap: 10px;
  align-items: center;
  margin-top: 24px;
  padding: 11px 16px;
  border-radius: 5px;
  background: var(--green);
  color: #ffffff;
  font-size: 0.85rem;
  font-weight: 800;
  text-decoration: none;
  transition: background-color 0.2s ease;
}

.vacancy-content a:hover {
  background: var(--green-hover);
}

.vacancies-empty {
  margin: 0;
  padding: 24px;
  border: 1px dashed var(--line);
  border-radius: 7px;
  background: #ffffff;
  color: var(--muted);
  line-height: 1.7;
  text-align: center;
}

.registration-section {
  padding: 92px 0;
  border-top: 1px solid var(--line);
  border-bottom: 1px solid var(--line);
  background: var(--surface);
}

.registration-grid {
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

.forms-list {
  display: grid;
  gap: 16px;
}

.opportunities-cta {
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

@media (max-width: 900px) {
  .hero-grid,
  .registration-grid {
    grid-template-columns: 1fr;
    gap: 44px;
  }

  .hero-summary {
    max-width: 560px;
  }

  .profiles-grid {
    grid-template-columns: 1fr;
  }

  .vacancy-card {
    grid-template-columns: 1fr;
  }

  .profile-card {
    min-height: auto;
  }

  .vacancy-image {
    height: 280px;
    min-height: 0;
  }
}

@media (max-width: 600px) {
  .page-container {
    width: min(100% - 32px, 1180px);
  }

  .call-banner-content {
    align-items: flex-start;
    flex-direction: column;
    gap: 24px;
  }

  .call-banner-content > a {
    width: 100%;
    justify-content: center;
  }

  .opportunities-hero {
    padding: 52px 0;
  }

  .opportunities-hero::before {
    display: none;
  }

  .opportunities-hero h1 {
    font-size: 2.25rem;
  }

  .profiles-section,
  .vacancies-section,
  .registration-section {
    padding: 68px 0;
  }

  .vacancy-content {
    padding: 26px 22px;
  }

  .vacancy-conditions {
    padding: 23px 20px;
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
  .cta-content > a,
  .call-banner-content > a,
  .vacancy-content a {
    transition: none;
  }
}
</style>
