<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>VetPulse Pro - Gestão Clínica &amp; Prontuário Veterinário</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
          },
          colors: {
            vet: {
              50: '#f0fdfa',
              100: '#ccfbf1',
              200: '#99f6e4',
              300: '#5eead4',
              400: '#2dd4bf',
              500: '#14b8a6',
              600: '#0d9488',
              700: '#0f766e',
              800: '#115e59',
              900: '#134e4a',
              950: '#042f2e',
            },
            petrol: {
              800: '#1e293b',
              900: '#0f172a',
            }
          }
        }
      }
    };
  </script>
  <style>
    * {
      box-sizing: border-box;
    }

    body {
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      background-color: #f8fafc;
      color: #0f172a;
    }

    #vp-toast {
      position: fixed;
      bottom: 20px;
      right: 20px;
      z-index: 100;
      max-width: 420px;
      transform: translateY(24px);
      opacity: 0;
      pointer-events: none;
      transition: all 0.24s ease;
    }

    #vp-toast.show {
      transform: translateY(0);
      opacity: 1;
      pointer-events: auto;
    }

    @media print {
      body {
        background: #ffffff !important;
      }
      .no-print {
        display: none !important;
      }
      #print-area-wrapper {
        display: block !important;
        position: static !important;
        width: 100% !important;
        margin: 0 !important;
        padding: 0 !important;
        box-shadow: none !important;
        border: none !important;
      }
      .print-page-break {
        page-break-before: always;
        break-before: page;
      }
    }
  </style>
</head>
<body class="min-h-screen bg-slate-50 text-slate-900 antialiased">

  <!-- Toast Banner -->
  <div id="vp-toast" role="status" aria-live="polite" class="bg-slate-900 text-white px-4 py-3 rounded-2xl shadow-2xl border border-slate-700 flex items-center gap-3 text-xs sm:text-sm font-semibold">
    <span class="w-2.5 h-2.5 rounded-full bg-vet-400 shrink-0"></span>
    <span id="vp-toast-msg">Ação concluída.</span>
  </div>

  <!-- ==================== LOGIN SCREEN: ACESSAR A CLÍNICA ==================== -->
  <div id="login-screen" class="min-h-screen flex items-center justify-center p-4 bg-gradient-to-br from-slate-900 via-petrol-900 to-vet-950">
    <div class="max-w-5xl w-full bg-white rounded-3xl shadow-2xl overflow-hidden grid grid-cols-1 lg:grid-cols-12 border border-slate-200/80">

      <!-- Left Panel: Brand & Demo Quick Access -->
      <div class="lg:col-span-5 bg-gradient-to-br from-petrol-900 via-slate-900 to-vet-900 text-white p-7 sm:p-8 flex flex-col justify-between gap-6">
        <div class="space-y-4">
          <div class="inline-flex items-center gap-2.5 bg-white/10 border border-white/15 px-3 py-1.5 rounded-full">
            <span class="w-2 h-2 rounded-full bg-vet-400"></span>
            <span class="text-[11px] font-bold uppercase tracking-wider text-vet-200">VetPulse Pro • Gestão Clínica &amp; Prontuário</span>
          </div>
          <h1 class="text-2xl sm:text-3xl font-extrabold tracking-tight leading-tight">
            Prontuário clínico, vacinas, receitas, PDV e controle da clínica.
          </h1>
          <p class="text-xs sm:text-sm text-slate-300 leading-relaxed">
            Acesso segmentado por função (Administrador sem atos privativos do veterinário, Médico(a)-Veterinário(a) com CRMV-UF e Recepção/Outros focada em cadastros, agenda, PDV e WhatsApp).
          </p>
        </div>

        <!-- Quick Demo Accounts -->
        <div class="space-y-2.5 bg-white/5 border border-white/10 rounded-2xl p-4">
          <div class="flex items-center justify-between">
            <p class="text-[11px] font-bold uppercase tracking-wider text-vet-300">Acesso Rápido (Perfis Demo)</p>
            <span class="text-[10px] text-slate-400">Senha padrão: 123</span>
          </div>

          <button type="button" onclick="app.quickLogin('admin')" class="w-full text-left px-3.5 py-2.5 rounded-xl bg-white/10 hover:bg-white/20 transition flex items-center justify-between gap-2 border border-white/5">
            <div>
              <p class="text-xs font-bold text-white">Carlos Alberto (Administrador)</p>
              <p class="text-[11px] text-slate-300">Gestão, equipe, PDV, timbre • Sem atos Vet</p>
            </div>
            <span class="text-[10px] font-extrabold px-2.5 py-1 rounded-full bg-amber-400 text-slate-950 shrink-0">Admin →</span>
          </button>

          <button type="button" onclick="app.quickLogin('vet2')" class="w-full text-left px-3.5 py-2.5 rounded-xl bg-white/10 hover:bg-white/20 transition flex items-center justify-between gap-2 border border-white/5">
            <div>
              <p class="text-xs font-bold text-white">Dra. Mariana Silveira (Médica-Veterinária)</p>
              <p class="text-[11px] text-slate-300">CRMV-SP 44821 • Prontuário, atestado &amp; doses</p>
            </div>
            <span class="text-[10px] font-extrabold px-2.5 py-1 rounded-full bg-vet-400 text-slate-950 shrink-0">Veterinária →</span>
          </button>

          <button type="button" onclick="app.quickLogin('recep')" class="w-full text-left px-3.5 py-2.5 rounded-xl bg-white/10 hover:bg-white/20 transition flex items-center justify-between gap-2 border border-white/5">
            <div>
              <p class="text-xs font-bold text-white">Juliana Souza (Outros / Recepção)</p>
              <p class="text-[11px] text-slate-300">Tutores, pets, agenda, PDV &amp; WhatsApp</p>
            </div>
            <span class="text-[10px] font-extrabold px-2.5 py-1 rounded-full bg-sky-300 text-slate-950 shrink-0">Recepção →</span>
          </button>
        </div>
      </div>

      <!-- Right Panel: Acessar a Clínica Form -->
      <div class="lg:col-span-7 p-7 sm:p-10 flex flex-col justify-center">
        <div class="max-w-md w-full mx-auto space-y-6">
          <div>
            <span class="text-[11px] font-extrabold uppercase tracking-wider text-vet-700">Portal da Clínica</span>
            <h2 class="text-2xl font-extrabold text-slate-900 mt-0.5">Acessar a Clínica</h2>
            <p class="text-xs sm:text-sm text-slate-500 mt-1">
              Entre com seu usuário ou e-mail e senha recebidos após a contratação ou cadastrados pela administração.
            </p>
          </div>

          <form onsubmit="app.handleLoginSubmit(event)" class="space-y-4">
            <div>
              <label for="login-username" class="block text-xs font-bold text-slate-700 mb-1">Usuário ou E-mail de Acesso *</label>
              <input id="login-username" name="username" required type="text" placeholder="Ex: admin, mariana.vet ou recepcao" class="w-full px-4 py-2.5 text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-vet-500 focus:border-vet-500 focus:outline-none">
            </div>

            <div>
              <label for="login-password" class="block text-xs font-bold text-slate-700 mb-1">Senha de Acesso *</label>
              <input id="login-password" name="password" required type="password" placeholder="••••••" class="w-full px-4 py-2.5 text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-vet-500 focus:border-vet-500 focus:outline-none">
            </div>

            <p id="login-error-msg" class="text-xs font-semibold text-rose-600 bg-rose-50 border border-rose-200 rounded-xl px-3 py-2 hidden"></p>

            <button type="submit" class="w-full py-3 bg-vet-600 hover:bg-vet-700 text-white font-bold text-sm rounded-xl shadow-md transition">
              Entrar na Clínica
            </button>
          </form>

          <!-- Subscription & Sales Control Trigger -->
          <div class="bg-slate-50 border border-slate-200 rounded-2xl p-4 space-y-2">
            <div class="flex items-center justify-between gap-2">
              <p class="text-xs font-extrabold text-slate-900">Assinatura via Cartão &amp; Controle de Vendas</p>
              <span class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-vet-100 text-vet-800">Mensal • Semestral • Anual</span>
            </div>
            <p class="text-xs text-slate-600 leading-relaxed">
              Simule uma compra com envio automático de acesso por e-mail ao Administrador da clínica e visualize o painel de vendas/renovações do criador do app.
            </p>
            <button type="button" onclick="app.openPlansModal()" class="w-full sm:w-auto inline-flex items-center justify-center gap-1.5 px-4 py-2 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-xs font-bold transition">
              Abrir Planos, Provisionamento &amp; Controle de Vendas →
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- ==================== MAIN APP SHELL ==================== -->
  <div id="app-shell" class="hidden min-h-screen flex flex-col">

    <!-- Top Navigation Bar -->
    <header class="no-print bg-white border-b border-slate-200 sticky top-0 z-30 shadow-2xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6">
        <div class="h-16 flex items-center justify-between gap-3">
          <div class="flex items-center gap-3 min-w-0">
            <div id="header-logo-box" class="w-10 h-10 rounded-xl bg-vet-600 text-white flex items-center justify-center font-extrabold text-sm shrink-0 overflow-hidden shadow-xs">
              VP
            </div>
            <div class="min-w-0">
              <div class="flex items-center gap-2">
                <span id="header-clinic-name" class="font-extrabold text-slate-900 text-sm sm:text-base truncate">VetPulse Clínica Veterinária</span>
                <button type="button" onclick="app.openPlansModal()" id="header-plan-badge" class="hidden sm:inline-flex items-center px-2.5 py-0.5 rounded-full text-[11px] font-bold bg-vet-100 text-vet-800 hover:bg-vet-200 transition shrink-0">
                  Clínica &amp; Hospital
                </button>
              </div>
              <p id="header-clinic-sub" class="text-[11px] text-slate-500 truncate">CRMV • Contato • Endereço</p>
            </div>
          </div>

          <div class="flex items-center gap-2 sm:gap-3 shrink-0">
            <button type="button" onclick="app.openPlansModal()" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-xs font-bold transition">
              <span>Vendas &amp; Planos</span>
            </button>

            <div id="user-session-badge" class="hidden md:flex flex-col text-right leading-tight">
              <span id="session-user-name" class="text-xs font-bold text-slate-900">Usuário</span>
              <span id="session-user-role" class="text-[10px] font-semibold text-vet-700">Perfil</span>
            </div>

            <button type="button" onclick="app.logout()" class="px-3 py-1.5 rounded-xl border border-slate-300 hover:bg-rose-50 hover:text-rose-700 hover:border-rose-200 text-xs font-bold text-slate-700 transition">
              Sair
            </button>
          </div>
        </div>

        <!-- Module Tabs -->
        <nav id="main-nav-tabs" aria-label="Módulos do sistema" class="flex items-center gap-1 overflow-x-auto pb-2 pt-0.5 text-xs sm:text-sm font-bold">
          <button type="button" data-nav="dashboard" onclick="app.navigate('dashboard')" class="nav-btn px-3.5 py-2 rounded-xl whitespace-nowrap transition">
            Visão Geral &amp; WhatsApp
          </button>
          <button type="button" data-nav="patients" onclick="app.navigate('patients')" class="nav-btn px-3.5 py-2 rounded-xl whitespace-nowrap transition">
            Tutores &amp; Pets
          </button>
          <button type="button" data-nav="schedule" onclick="app.navigate('schedule')" class="nav-btn px-3.5 py-2 rounded-xl whitespace-nowrap transition">
            Agenda de Serviços
          </button>
          <button type="button" data-nav="record" onclick="app.navigate('record')" class="nav-btn px-3.5 py-2 rounded-xl whitespace-nowrap transition">
            Prontuário, Receitas &amp; Exames
          </button>
          <button type="button" data-nav="pdv" onclick="app.navigate('pdv')" class="nav-btn px-3.5 py-2 rounded-xl whitespace-nowrap transition">
            Frente de Caixa (PDV)
          </button>
          <button type="button" data-nav="team" onclick="app.navigate('team')" class="nav-btn px-3.5 py-2 rounded-xl whitespace-nowrap transition">
            Equipe, Vedações &amp; Timbre
          </button>
        </nav>
      </div>
    </header>

    <!-- Main Workspace -->
    <main class="no-print flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 py-6 space-y-6">

      <!-- Role Restriction Banner -->
      <div id="role-context-banner" class="bg-white border border-slate-200 rounded-2xl p-3.5 sm:px-5 flex flex-col sm:flex-row sm:items-center justify-between gap-2 shadow-2xs">
        <div class="flex items-center gap-2.5 text-xs">
          <span id="role-banner-dot" class="w-2.5 h-2.5 rounded-full bg-vet-600 shrink-0"></span>
          <span id="role-banner-text" class="text-slate-700 font-medium">Sessão ativa.</span>
        </div>
        <div id="mobile-session-info" class="md:hidden text-[11px] font-bold text-slate-500"></div>
      </div>

      <!-- ==================== VIEW 1: DASHBOARD & WHATSAPP ==================== -->
      <section id="view-dashboard" class="app-view space-y-6">
        <div class="grid grid-cols-2 lg:grid-cols-4 gap-4">
          <div class="bg-white border border-slate-200 rounded-2xl p-4 shadow-2xs">
            <p class="text-xs font-semibold text-slate-500">Tutores &amp; Pets Ativos</p>
            <p id="kpi-pets-count" class="text-2xl sm:text-3xl font-extrabold text-slate-900 mt-1">0</p>
            <p id="kpi-tutors-sub" class="text-[11px] text-slate-500 mt-1">0 tutores cadastrados</p>
          </div>

          <div class="bg-white border border-slate-200 rounded-2xl p-4 shadow-2xs">
            <p class="text-xs font-semibold text-slate-500">Agendamentos Hoje</p>
            <p id="kpi-today-appts" class="text-2xl sm:text-3xl font-extrabold text-vet-700 mt-1">0</p>
            <p id="kpi-total-appts" class="text-[11px] text-slate-500 mt-1">0 na agenda geral</p>
          </div>

          <div class="bg-white border border-slate-200 rounded-2xl p-4 shadow-2xs">
            <p class="text-xs font-semibold text-slate-500">Alertas de Revacinação</p>
            <p id="kpi-vaccine-alerts" class="text-2xl sm:text-3xl font-extrabold text-amber-600 mt-1">0</p>
            <p class="text-[11px] text-slate-500 mt-1">Vencidos ou próximos 30 dias</p>
          </div>

          <div class="bg-white border border-slate-200 rounded-2xl p-4 shadow-2xs">
            <p class="text-xs font-semibold text-slate-500">Faturamento do Dia (PDV)</p>
            <p id="kpi-pdv-day" class="text-2xl sm:text-3xl font-extrabold text-petrol-900 mt-1">R$ 0,00</p>
            <p id="kpi-docs-count" class="text-[11px] text-slate-500 mt-1">0 documentos emitidos</p>
          </div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
          <div class="lg:col-span-7 bg-white border border-slate-200 rounded-2xl p-5 shadow-2xs space-y-4">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <div>
                <h2 class="text-base sm:text-lg font-extrabold text-slate-900">Avisos de Revacinação &amp; WhatsApp (1 Clique)</h2>
                <p class="text-xs text-slate-500">Gera mensagem personalizada para o tutor e abre o WhatsApp ou copia o texto.</p>
              </div>
              <span class="text-[11px] font-bold px-2.5 py-1 rounded-full bg-emerald-100 text-emerald-800">Modo Semi-Automático (Sem Custo API)</span>
            </div>

            <div id="dashboard-vaccine-alerts" class="space-y-3"></div>

            <!-- Active WhatsApp Composer Box -->
            <div id="wa-composer-box" class="hidden bg-emerald-50/70 border border-emerald-200 rounded-2xl p-4 space-y-3">
              <div class="flex items-center justify-between gap-2">
                <p id="wa-composer-title" class="text-xs font-extrabold text-emerald-950">Mensagem Pronta para Envio</p>
                <button type="button" onclick="app.closeWaComposer()" class="text-xs font-bold text-slate-500 hover:text-slate-800">Fechar</button>
              </div>
              <textarea id="wa-composer-text" rows="5" class="w-full p-3 text-xs bg-white border border-emerald-200 rounded-xl text-slate-800 focus:ring-2 focus:ring-emerald-500 focus:outline-none"></textarea>
              <div class="flex flex-wrap items-center gap-2">
                <button type="button" onclick="app.copyWaMessage()" class="px-3.5 py-2 rounded-xl bg-white border border-emerald-300 hover:bg-emerald-100 text-emerald-900 text-xs font-bold transition">
                  Copiar Mensagem
                </button>
                <a id="wa-composer-link" href="#" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 px-4 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold shadow-2xs transition">
                  Abrir WhatsApp do Tutor →
                </a>
              </div>
            </div>
          </div>

          <div class="lg:col-span-5 bg-white border border-slate-200 rounded-2xl p-5 shadow-2xs space-y-4">
            <div class="flex items-center justify-between gap-2">
              <div>
                <h2 class="text-base sm:text-lg font-extrabold text-slate-900">Agenda de Hoje</h2>
                <p id="dashboard-today-label" class="text-xs text-slate-500">Data atual</p>
              </div>
              <button type="button" onclick="app.openNewAppointmentModal()" class="px-3 py-1.5 rounded-xl bg-vet-600 hover:bg-vet-700 text-white text-xs font-bold transition">
                + Agendar
              </button>
            </div>
            <div id="dashboard-today-list" class="space-y-2.5"></div>
          </div>
        </div>
      </section>

      <!-- ==================== VIEW 2: TUTORES & PETS ==================== -->
      <section id="view-patients" class="app-view hidden space-y-5">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 bg-white border border-slate-200 rounded-2xl p-4 shadow-2xs">
          <div>
            <h2 class="text-lg font-extrabold text-slate-900">Cadastro de Tutores &amp; Pets</h2>
            <p class="text-xs text-slate-500">Cadastre, edite ou exclua tutores e pets, envie WhatsApp e abra o prontuário ou comanda.</p>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            <input id="patients-search" type="search" oninput="app.renderPatients()" placeholder="Buscar pet, raça ou tutor..." class="px-3.5 py-2 text-xs sm:text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-vet-500 focus:outline-none">
            <button type="button" onclick="app.openNewTutorModal()" class="px-3.5 py-2 rounded-xl border border-slate-300 hover:bg-slate-50 text-slate-800 text-xs font-bold transition">
              + Novo Tutor
            </button>
            <button type="button" onclick="app.openNewPetModal()" class="px-3.5 py-2 rounded-xl bg-vet-600 hover:bg-vet-700 text-white text-xs font-bold transition">
              + Cadastrar Pet
            </button>
          </div>
        </div>

        <!-- Tutors Quick Directory (Edit / Delete Tutor) -->
        <div class="bg-white border border-slate-200 rounded-2xl p-4 shadow-2xs space-y-2.5">
          <div class="flex items-center justify-between">
            <h3 class="text-xs font-extrabold uppercase tracking-wider text-slate-600">Tutores Cadastrados (Editar / Excluir / WhatsApp)</h3>
            <span id="tutors-count-badge" class="text-[11px] font-bold text-slate-500">0 tutores</span>
          </div>
          <div id="tutors-directory-list" class="grid grid-cols-1 md:grid-cols-3 gap-2.5"></div>
        </div>

        <div id="pets-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4"></div>
      </section>

      <!-- ==================== VIEW 3: AGENDA DE SERVIÇOS ==================== -->
      <section id="view-schedule" class="app-view hidden space-y-5">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 bg-white border border-slate-200 rounded-2xl p-4 shadow-2xs">
          <div>
            <h2 class="text-lg font-extrabold text-slate-900">Agenda de Consultas, Vacinas, Exames &amp; Serviços</h2>
            <p class="text-xs text-slate-500">Agende atendimentos, abra a comanda no consultório/PDV e confirme via WhatsApp.</p>
          </div>
          <div class="flex flex-wrap items-center gap-2">
            <select id="schedule-filter-type" onchange="app.renderSchedule()" class="px-3 py-2 text-xs font-bold border border-slate-300 rounded-xl bg-white text-slate-700">
              <option value="all">Todos os serviços</option>
              <option value="Consulta Clínica">Consulta Clínica</option>
              <option value="Vacinação">Vacinação</option>
              <option value="Exames Laboratoriais">Exames Laboratoriais</option>
              <option value="Exame de Imagem">Exame de Imagem</option>
              <option value="Retorno / Curativo">Retorno / Curativo</option>
            </select>
            <button type="button" onclick="app.openNewAppointmentModal()" class="px-4 py-2 rounded-xl bg-vet-600 hover:bg-vet-700 text-white text-xs font-bold transition">
              + Novo Agendamento
            </button>
          </div>
        </div>

        <div id="schedule-list" class="space-y-3"></div>
      </section>

      <!-- ==================== VIEW 4: PRONTUÁRIO, RECEITAS & EXAMES (VET ONLY) ==================== -->
      <section id="view-record" class="app-view hidden space-y-5">
        <div id="record-restricted-box" class="hidden bg-amber-50 border border-amber-300 rounded-2xl p-6 text-center space-y-2">
          <p class="text-sm font-extrabold text-amber-950">Acesso Restrito aos Atos Privativos do Médico-Veterinário</p>
          <p class="text-xs text-amber-800 max-w-xl mx-auto">
            O Prontuário Clínico, a emissão de Receituários (Simples e Controle Especial em 2 vias), Atestado Sanitário, Requisições de Exames e Documentos Clínicos são exclusivos de profissionais com registro ativo no CRMV.
          </p>
        </div>

        <div id="record-workspace" class="space-y-5">
          <div class="bg-white border border-slate-200 rounded-2xl p-4 sm:p-5 shadow-2xs flex flex-col lg:flex-row lg:items-center justify-between gap-4">
            <div class="flex flex-col sm:flex-row sm:items-center gap-3 flex-1">
              <div class="flex-1 max-w-md">
                <label for="record-pet-select" class="block text-[11px] font-bold uppercase tracking-wider text-slate-500 mb-1">Paciente em Atendimento</label>
                <select id="record-pet-select" onchange="app.selectPetForRecord(this.value)" class="w-full px-3.5 py-2.5 text-sm font-bold border border-slate-300 rounded-xl bg-slate-50 text-slate-900 focus:ring-2 focus:ring-vet-500 focus:outline-none"></select>
              </div>
              <div id="record-pet-summary" class="text-xs text-slate-600 space-y-0.5"></div>
            </div>

            <div class="flex flex-wrap items-center gap-2">
              <button type="button" onclick="app.openComandaForPet(app.selectedPetId)" class="px-3.5 py-2 rounded-xl bg-petrol-900 hover:bg-slate-800 text-white text-xs font-bold transition">
                Lançar na Conta / PDV
              </button>
              <button type="button" onclick="app.openNewAppointmentModal(app.selectedPetId)" class="px-3.5 py-2 rounded-xl border border-slate-300 hover:bg-slate-50 text-xs font-bold text-slate-800 transition">
                + Agendar Retorno
              </button>
            </div>
          </div>

          <!-- Record Sub-Tabs -->
          <div class="flex items-center gap-1.5 overflow-x-auto pb-1 text-xs sm:text-sm font-bold">
            <button type="button" data-rtab="clinical" onclick="app.switchRecordTab('clinical')" class="rtab-btn px-3.5 py-2 rounded-xl whitespace-nowrap transition">
              Anamnese &amp; Exame Físico
            </button>
            <button type="button" data-rtab="exams" onclick="app.switchRecordTab('exams')" class="rtab-btn px-3.5 py-2 rounded-xl whitespace-nowrap transition">
              Exames Laboratoriais
            </button>
            <button type="button" data-rtab="vaccines" onclick="app.switchRecordTab('vaccines')" class="rtab-btn px-3.5 py-2 rounded-xl whitespace-nowrap transition">
              Vacinação &amp; Protocolos
            </button>
            <button type="button" data-rtab="documents" onclick="app.switchRecordTab('documents')" class="rtab-btn px-3.5 py-2 rounded-xl whitespace-nowrap transition">
              Receitas, Atestado &amp; Docs
            </button>
            <button type="button" data-rtab="attachments" onclick="app.switchRecordTab('attachments')" class="rtab-btn px-3.5 py-2 rounded-xl whitespace-nowrap transition">
              Anexos (PDF &amp; Imagens)
            </button>
          </div>

          <!-- Sub-Tab 1: Anamnese & Exame Físico -->
          <div id="rtab-clinical" class="record-subtab grid grid-cols-1 lg:grid-cols-12 gap-5">
            <form onsubmit="app.saveClinicalNote(event)" class="lg:col-span-6 bg-white border border-slate-200 rounded-2xl p-5 shadow-2xs space-y-3.5">
              <h3 class="text-base font-extrabold text-slate-900">Novo Registro: Anamnese &amp; Exame Físico</h3>

              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">Queixa Principal &amp; Anamnese *</label>
                <textarea id="cn-complaint" required rows="3" placeholder="Histórico do quadro, alimentação, ingestão hídrica, fezes/urina, evolução..." class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-xl focus:ring-2 focus:ring-vet-500 focus:outline-none"></textarea>
              </div>

              <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5">
                <div>
                  <label class="block text-[11px] font-bold text-slate-700 mb-1">Peso (kg)</label>
                  <input id="cn-weight" type="text" placeholder="Ex: 14.2" class="w-full px-2.5 py-2 text-xs border border-slate-300 rounded-xl">
                </div>
                <div>
                  <label class="block text-[11px] font-bold text-slate-700 mb-1">Temp. (°C)</label>
                  <input id="cn-temp" type="text" placeholder="Ex: 38.6" class="w-full px-2.5 py-2 text-xs border border-slate-300 rounded-xl">
                </div>
                <div>
                  <label class="block text-[11px] font-bold text-slate-700 mb-1">FC (bpm)</label>
                  <input id="cn-hr" type="text" placeholder="Ex: 110" class="w-full px-2.5 py-2 text-xs border border-slate-300 rounded-xl">
                </div>
                <div>
                  <label class="block text-[11px] font-bold text-slate-700 mb-1">FR (mpm)</label>
                  <input id="cn-rr" type="text" placeholder="Ex: 28" class="w-full px-2.5 py-2 text-xs border border-slate-300 rounded-xl">
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
                <div>
                  <label class="block text-[11px] font-bold text-slate-700 mb-1">Mucosas &amp; TPC</label>
                  <input id="cn-mucosa" type="text" placeholder="Ex: Róseas, TPC < 2s" class="w-full px-2.5 py-2 text-xs border border-slate-300 rounded-xl">
                </div>
                <div>
                  <label class="block text-[11px] font-bold text-slate-700 mb-1">Hidratação &amp; Linfonodos</label>
                  <input id="cn-hydration" type="text" placeholder="Ex: Normohidratado" class="w-full px-2.5 py-2 text-xs border border-slate-300 rounded-xl">
                </div>
                <div>
                  <label class="block text-[11px] font-bold text-slate-700 mb-1">Exame Físico Geral</label>
                  <input id="cn-exam" type="text" placeholder="Ausculta, palpação abdominal..." class="w-full px-2.5 py-2 text-xs border border-slate-300 rounded-xl">
                </div>
              </div>

              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">Suspeita / Diagnóstico Clínico *</label>
                <input id="cn-diagnosis" required type="text" placeholder="Ex: Dermatite alérgica secundária / Check-up preventivo" class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-xl">
              </div>

              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">Conduta &amp; Orientações ao Tutor</label>
                <textarea id="cn-plan" rows="2" placeholder="Conduta adotada, sinais de alerta para retorno imediato..." class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-xl"></textarea>
              </div>

              <button type="submit" class="w-full py-2.5 bg-vet-600 hover:bg-vet-700 text-white text-xs sm:text-sm font-bold rounded-xl shadow-2xs transition">
                Salvar Atendimento no Prontuário
              </button>
            </form>

            <div class="lg:col-span-6 bg-white border border-slate-200 rounded-2xl p-5 shadow-2xs space-y-3">
              <h3 class="text-base font-extrabold text-slate-900">Histórico Clínico do Paciente</h3>
              <div id="clinical-notes-list" class="space-y-3 max-h-[640px] overflow-y-auto pr-1"></div>
            </div>
          </div>

          <!-- Sub-Tab 2: Exames Laboratoriais -->
          <div id="rtab-exams" class="record-subtab hidden grid-cols-1 lg:grid-cols-12 gap-5">
            <form onsubmit="app.saveLabExam(event)" class="lg:col-span-5 bg-white border border-slate-200 rounded-2xl p-5 shadow-2xs space-y-3.5">
              <h3 class="text-base font-extrabold text-slate-900">Registrar Exame Laboratorial</h3>
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">Tipo / Painel do Exame *</label>
                <input id="lab-name" required type="text" placeholder="Ex: Hemograma Completo + ALT/Creatinina" class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-xl">
              </div>
              <div class="grid grid-cols-2 gap-3">
                <div>
                  <label class="block text-xs font-bold text-slate-700 mb-1">Data do Exame *</label>
                  <input id="lab-date" required type="date" class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-xl">
                </div>
                <div>
                  <label class="block text-xs font-bold text-slate-700 mb-1">Laboratório</label>
                  <input id="lab-provider" type="text" placeholder="Ex: LabVet Diagnósticos" class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-xl">
                </div>
              </div>
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">Resultados &amp; Valores de Referência *</label>
                <textarea id="lab-results" required rows="4" placeholder="Ex: Eritrócitos 6.8 mi/µL; Leucócitos 11.400/µL; Plaquetas 290 mil/µL; ALT 42 U/L; Creatinina 1,1 mg/dL." class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-xl"></textarea>
              </div>
              <div>
                <label class="block text-xs font-bold text-slate-700 mb-1">Interpretação Clínica do Veterinário</label>
                <textarea id="lab-notes" rows="2" placeholder="Conclusão laboratorial e correlação com o quadro clínico..." class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-xl"></textarea>
              </div>
              <button type="submit" class="w-full py-2.5 bg-vet-600 hover:bg-vet-700 text-white text-xs sm:text-sm font-bold rounded-xl transition">
                Salvar Resultado Laboratorial
              </button>
            </form>

            <div class="lg:col-span-7 bg-white border border-slate-200 rounded-2xl p-5 shadow-2xs space-y-3">
              <h3 class="text-base font-extrabold text-slate-900">Exames Laboratoriais Registrados</h3>
              <div id="lab-exams-list" class="space-y-3"></div>
            </div>
          </div>

          <!-- Sub-Tab 3: Vacinação & Protocolos (Cão e Gato) -->
          <div id="rtab-vaccines" class="record-subtab hidden space-y-5">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
              <div class="lg:col-span-5 space-y-4">
                <div class="bg-vet-50 border border-vet-200 rounded-2xl p-5 space-y-3">
                  <h3 class="text-sm font-extrabold text-vet-950">Aplicar Protocolo Vacinal Automático (Cão / Gato)</h3>
                  <p class="text-xs text-vet-800">Gera doses programadas com datas de revacinação automáticas para envio via WhatsApp ao tutor.</p>
                  <div class="flex flex-col sm:flex-row gap-2">
                    <select id="vaccine-protocol-select" class="flex-1 px-3 py-2 text-xs font-bold bg-white border border-vet-300 rounded-xl text-slate-900">
                      <option value="canine_puppy">Cão Filhote — Protocolo V10 + Antirrábica</option>
                      <option value="canine_adult">Cão Adulto — Reforço Anual V10 + Antirrábica + Giárdia</option>
                      <option value="feline_kitten">Gato Filhote — Protocolo V4/V5 + Antirrábica</option>
                      <option value="feline_adult">Gato Adulto — Reforço Anual V4/V5 + Antirrábica</option>
                    </select>
                    <button type="button" onclick="app.applyVaccineProtocol()" class="px-3.5 py-2 rounded-xl bg-vet-700 hover:bg-vet-800 text-white text-xs font-bold whitespace-nowrap transition">
                      Gerar Protocolo
                    </button>
                  </div>
                </div>

                <form onsubmit="app.saveSingleVaccine(event)" class="bg-white border border-slate-200 rounded-2xl p-5 shadow-2xs space-y-3">
                  <h3 class="text-sm font-extrabold text-slate-900">Registrar Vacina / Revacinação Avulsa</h3>
                  <div>
                    <label class="block text-xs font-bold text-slate-700 mb-1">Nome da Vacina *</label>
                    <input id="vac-name" required type="text" placeholder="Ex: V10 Importada / Antirrábica / V4 Felina" class="w-full px-3 py-2 text-xs border border-slate-300 rounded-xl">
                  </div>
                  <div class="grid grid-cols-2 gap-2.5">
                    <div>
                      <label class="block text-xs font-bold text-slate-700 mb-1">Lote / Fabricante</label>
                      <input id="vac-batch" type="text" placeholder="Ex: LT-9082A" class="w-full px-3 py-2 text-xs border border-slate-300 rounded-xl">
                    </div>
                    <div>
                      <label class="block text-xs font-bold text-slate-700 mb-1">Data de Aplicação</label>
                      <input id="vac-applied-date" type="date" class="w-full px-3 py-2 text-xs border border-slate-300 rounded-xl">
                    </div>
                  </div>
                  <div>
                    <label class="block text-xs font-bold text-slate-700 mb-1">Data Programada de Revacinação *</label>
                    <input id="vac-next-date" required type="date" class="w-full px-3 py-2 text-xs border border-slate-300 rounded-xl">
                  </div>
                  <button type="submit" class="w-full py-2.5 bg-vet-600 hover:bg-vet-700 text-white text-xs font-bold rounded-xl transition">
                    Salvar Vacina &amp; Programar Revacinação
                  </button>
                </form>
              </div>

              <div class="lg:col-span-7 bg-white border border-slate-200 rounded-2xl p-5 shadow-2xs space-y-3">
                <h3 class="text-base font-extrabold text-slate-900">Carteira Vacinal &amp; Datas de Revacinação</h3>
                <div id="vaccines-list" class="space-y-3"></div>
              </div>
            </div>
          </div>

          <!-- Sub-Tab 4: Receitas, Atestado Sanitário, Requisição de Exames & Outros Documentos Timbrados -->
          <div id="rtab-documents" class="record-subtab hidden grid-cols-1 lg:grid-cols-12 gap-5">
            <div class="lg:col-span-7 bg-white border border-slate-200 rounded-2xl p-5 shadow-2xs space-y-4">
              <div>
                <h3 class="text-base font-extrabold text-slate-900">Emissor de Documentos Timbrados (CRMV-UF)</h3>
                <p class="text-xs text-slate-500">Assinado automaticamente com o nome, título e CRMV-UF do médico-veterinário logado.</p>
              </div>

              <!-- Document Builder Mode Switcher -->
              <div class="grid grid-cols-2 sm:grid-cols-5 gap-1.5 bg-slate-100 p-1 rounded-xl text-xs font-bold">
                <button type="button" data-docmode="simple_rx" onclick="app.switchDocBuilder('simple_rx')" class="docmode-btn py-2 px-2 rounded-lg transition
