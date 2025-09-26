<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Emissão de Notas - EcoGestor</title>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@600;700&family=Inter:wght@400;500&family=Montserrat:wght@500&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --verde-floresta: #1B5E20;
            --verde-claro: #66BB6A;
            --azul-esmeralda: #00796B;
            --marrom-terra: #4E342E;
            --bege-areia: #FFF3E0;
            --dourado: #FFC107;
            --cinza-claro: #f5f5f5;
            --cinza-escuro: #333;
            --branco: #ffffff;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Inter', sans-serif;
            color: var(--cinza-escuro);
            background-color: var(--cinza-claro);
            line-height: 1.6;
        }
        
        h1, h2, h3, h4 {
            font-family: 'Poppins', sans-serif;
            font-weight: 700;
            color: var(--verde-floresta);
        }
        
        button {
            font-family: 'Montserrat', sans-serif;
            font-weight: 500;
            cursor: pointer;
            transition: all 0.3s ease;
        }
        
        .container {
            display: flex;
            min-height: 100vh;
        }
        
        /* Sidebar */
        .sidebar {
            width: 240px;
            background-color: var(--verde-floresta);
            color: var(--branco);
            padding: 20px 0;
            position: fixed;
            height: 100vh;
            transition: all 0.3s ease;
            z-index: 1000;
        }
        
        .sidebar-logo {
            padding: 0 20px 30px;
            border-bottom: 1px solid rgba(255,255,255,0.1);
            margin-bottom: 20px;
        }
        
        .sidebar-logo h2 {
            color: var(--branco);
            font-size: 24px;
        }
        
        .sidebar-menu {
            list-style: none;
        }
        
        .sidebar-menu li {
            margin-bottom: 5px;
        }
        
        .sidebar-menu a {
            display: flex;
            align-items: center;
            padding: 12px 20px;
            color: rgba(255,255,255,0.8);
            text-decoration: none;
            transition: all 0.3s;
        }
        
        .sidebar-menu a:hover, .sidebar-menu a.active {
            background-color: rgba(255,255,255,0.1);
            color: var(--branco);
            border-left: 4px solid var(--dourado);
        }
        
        .sidebar-menu .icon {
            margin-right: 10px;
            width: 20px;
            height: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        
        /* Main Content */
        .main-content {
            flex: 1;
            margin-left: 240px;
            transition: all 0.3s ease;
        }
        
        /* Topbar */
        .topbar {
            background-color: var(--branco);
            height: 70px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 0 30px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.05);
            position: sticky;
            top: 0;
            z-index: 100;
        }
        
        .topbar-left {
            display: flex;
            align-items: center;
        }
        
        .menu-toggle {
            display: none;
            background: none;
            border: none;
            font-size: 20px;
            color: var(--verde-floresta);
            margin-right: 15px;
        }
        
        .page-title {
            font-size: 22px;
            color: var(--verde-floresta);
        }
        
        .topbar-search {
            position: relative;
            width: 300px;
        }
        
        .topbar-search input {
            width: 100%;
            padding: 10px 15px 10px 40px;
            border: 1px solid #e0e0e0;
            border-radius: 20px;
            font-size: 14px;
            outline: none;
        }
        
        .topbar-search .search-icon {
            position: absolute;
            left: 15px;
            top: 50%;
            transform: translateY(-50%);
            color: #999;
        }
        
        .topbar-actions {
            display: flex;
            align-items: center;
        }
        
        .topbar-actions .action-btn {
            background: none;
            border: none;
            width: 40px;
            height: 40px;
            border-radius: 50%;
            margin-left: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #666;
            transition: all 0.3s;
            position: relative;
        }
        
        .topbar-actions .action-btn:hover {
            background-color: #f5f5f5;
        }
        
        .notification-badge {
            position: absolute;
            top: 5px;
            right: 5px;
            background-color: var(--dourado);
            color: var(--branco);
            border-radius: 50%;
            width: 18px;
            height: 18px;
            font-size: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        
        .topbar-actions .user-profile {
            display: flex;
            align-items: center;
            margin-left: 20px;
            cursor: pointer;
        }
        
        .topbar-actions .user-avatar {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            background-color: var(--azul-esmeralda);
            color: var(--branco);
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: bold;
            margin-right: 10px;
        }
        
        /* Invoices Page */
        .invoices-page {
            padding: 30px;
        }
        
        .page-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 30px;
        }
        
        .page-actions {
            display: flex;
            gap: 15px;
        }
        
        .btn-primary {
            background-color: var(--verde-floresta);
            color: var(--branco);
            border: none;
            padding: 10px 20px;
            border-radius: 5px;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        
        .btn-primary:hover {
            background-color: #124116;
        }
        
        .btn-secondary {
            background-color: var(--branco);
            color: var(--verde-floresta);
            border: 1px solid var(--verde-floresta);
            padding: 10px 20px;
            border-radius: 5px;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        
        .btn-secondary:hover {
            background-color: #f0f0f0;
        }
        
        .invoices-stats {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }
        
        .stat-card {
            background-color: var(--branco);
            border-radius: 10px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.05);
            padding: 20px;
            transition: transform 0.3s ease;
        }
        
        .stat-card:hover {
            transform: translateY(-5px);
        }
        
        .stat-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
        }
        
        .stat-title {
            font-size: 16px;
            color: #555;
        }
        
        .stat-icon {
            width: 40px;
            height: 40px;
            border-radius: 8px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--branco);
        }
        
        .stat-icon.green {
            background-color: var(--verde-claro);
        }
        
        .stat-icon.blue {
            background-color: var(--azul-esmeralda);
        }
        
        .stat-icon.brown {
            background-color: var(--marrom-terra);
        }
        
        .stat-icon.gold {
            background-color: var(--dourado);
        }
        
        .stat-value {
            font-size: 28px;
            font-weight: bold;
            margin-bottom: 5px;
        }
        
        .stat-trend {
            font-size: 14px;
            color: #666;
        }
        
        .stat-trend.positive {
            color: var(--verde-claro);
        }
        
        .stat-trend.negative {
            color: #f44336;
        }
        
        .invoices-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
        }
        
        .content-section {
            background-color: var(--branco);
            border-radius: 10px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.05);
            padding: 20px;
            margin-bottom: 20px;
        }
        
        .section-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
            padding-bottom: 15px;
            border-bottom: 1px solid #eee;
        }
        
        .section-title {
            font-size: 18px;
            color: #333;
        }
        
        .section-actions {
            display: flex;
            gap: 10px;
        }
        
        .section-actions button {
            background: none;
            border: none;
            color: #666;
            font-size: 14px;
        }
        
        .section-actions button:hover {
            color: var(--verde-floresta);
        }
        
        /* Invoice Form */
        .invoice-form {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
        }
        
        .form-group {
            margin-bottom: 15px;
        }
        
        .form-group.full-width {
            grid-column: 1 / -1;
        }
        
        .form-label {
            display: block;
            margin-bottom: 5px;
            font-weight: 500;
            color: #555;
        }
        
        .form-control {
            width: 100%;
            padding: 10px 15px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 14px;
            transition: border 0.3s;
        }
        
        .form-control:focus {
            border-color: var(--verde-claro);
            outline: none;
        }
        
        .form-select {
            width: 100%;
            padding: 10px 15px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 14px;
            background-color: var(--branco);
            cursor: pointer;
        }
        
        .form-row {
            display: flex;
            gap: 15px;
        }
        
        .form-row .form-group {
            flex: 1;
        }
        
        .invoice-items {
            margin-top: 20px;
        }
        
        .items-header {
            display: grid;
            grid-template-columns: 2fr 1fr 1fr 1fr 1fr;
            gap: 10px;
            padding: 10px 0;
            border-bottom: 1px solid #eee;
            font-weight: 500;
            color: #555;
        }
        
        .invoice-item {
            display: grid;
            grid-template-columns: 2fr 1fr 1fr 1fr 1fr;
            gap: 10px;
            padding: 15px 0;
            border-bottom: 1px solid #eee;
        }
        
        .item-actions {
            display: flex;
            gap: 5px;
        }
        
        .item-action-btn {
            background: none;
            border: none;
            color: #777;
            cursor: pointer;
        }
        
        .item-action-btn:hover {
            color: var(--verde-floresta);
        }
        
        .add-item-btn {
            background-color: var(--bege-areia);
            border: 1px dashed var(--marrom-terra);
            color: var(--marrom-terra);
            padding: 10px;
            border-radius: 5px;
            width: 100%;
            margin-top: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 5px;
        }
        
        .add-item-btn:hover {
            background-color: #ffe9c9;
        }
        
        .invoice-totals {
            margin-top: 20px;
            text-align: right;
        }
        
        .total-row {
            display: flex;
            justify-content: space-between;
            padding: 5px 0;
        }
        
        .total-label {
            font-weight: 500;
        }
        
        .total-value {
            font-weight: bold;
            min-width: 120px;
        }
        
        .grand-total {
            font-size: 18px;
            color: var(--verde-floresta);
            border-top: 1px solid #eee;
            padding-top: 10px;
            margin-top: 10px;
        }
        
        .form-actions {
            display: flex;
            justify-content: flex-end;
            gap: 15px;
            margin-top: 20px;
        }
        
        /* Integration Links */
        .integration-links {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 15px;
            margin-top: 20px;
        }
        
        .integration-link {
            background-color: var(--bege-areia);
            border: none;
            border-radius: 8px;
            padding: 15px;
            display: flex;
            align-items: center;
            gap: 10px;
            transition: all 0.3s;
            text-decoration: none;
            color: var(--marrom-terra);
        }
        
        .integration-link:hover {
            background-color: #ffe9c9;
            transform: translateY(-3px);
        }
        
        .integration-link i {
            font-size: 20px;
        }
        
        /* Recent Invoices */
        .invoices-table {
            width: 100%;
            border-collapse: collapse;
        }
        
        .invoices-table th {
            text-align: left;
            padding: 12px 15px;
            border-bottom: 1px solid #eee;
            font-weight: 600;
            color: #555;
        }
        
        .invoices-table td {
            padding: 12px 15px;
            border-bottom: 1px solid #eee;
        }
        
        .invoices-table tr:hover {
            background-color: #f9f9f9;
        }
        
        .invoice-number {
            font-weight: 500;
            color: var(--verde-floresta);
        }
        
        .client-name {
            font-weight: 500;
        }
        
        .status-badge {
            padding: 5px 10px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: 500;
        }
        
        .status-badge.pending {
            background-color: #fff8e1;
            color: #f57f17;
        }
        
        .status-badge.approved {
            background-color: #e8f5e9;
            color: #2e7d32;
        }
        
        .status-badge.cancelled {
            background-color: #ffebee;
            color: #d32f2f;
        }
        
        .status-badge.issued {
            background-color: #e3f2fd;
            color: #1565c0;
        }
        
        .action-buttons {
            display: flex;
            gap: 5px;
        }
        
        .action-btn {
            background: none;
            border: none;
            color: #777;
            font-size: 14px;
            width: 30px;
            height: 30px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        
        .action-btn:hover {
            background-color: #f0f0f0;
            color: var(--verde-floresta);
        }
        
        /* Responsive */
        @media (max-width: 992px) {
            .sidebar {
                width: 70px;
                overflow: hidden;
            }
            
            .sidebar-logo {
                padding: 0 10px 20px;
                text-align: center;
            }
            
            .sidebar-logo h2 {
                display: none;
            }
            
            .sidebar-menu a span {
                display: none;
            }
            
            .sidebar-menu a {
                justify-content: center;
                padding: 15px 0;
            }
            
            .sidebar-menu .icon {
                margin-right: 0;
            }
            
            .main-content {
                margin-left: 70px;
            }
            
            .invoices-content {
                grid-template-columns: 1fr;
            }
        }
        
        @media (max-width: 768px) {
            .topbar {
                padding: 0 15px;
            }
            
            .topbar-search {
                width: 200px;
            }
            
            .invoices-page {
                padding: 20px 15px;
            }
            
            .invoices-stats {
                grid-template-columns: 1fr;
            }
            
            .page-header {
                flex-direction: column;
                align-items: flex-start;
                gap: 15px;
            }
            
            .page-actions {
                width: 100%;
                justify-content: space-between;
            }
            
            .invoice-form {
                grid-template-columns: 1fr;
            }
            
            .items-header, .invoice-item {
                grid-template-columns: 1fr 1fr;
                gap: 5px;
            }
            
            .items-header span:nth-child(3),
            .items-header span:nth-child(4),
            .invoice-item div:nth-child(3),
            .invoice-item div:nth-child(4) {
                display: none;
            }
        }
        
        @media (max-width: 576px) {
            .sidebar {
                transform: translateX(-100%);
                width: 240px;
            }
            
            .sidebar.active {
                transform: translateX(0);
            }
            
            .main-content {
                margin-left: 0;
            }
            
            .menu-toggle {
                display: block;
            }
            
            .topbar-search {
                display: none;
            }
            
            .user-profile span {
                display: none;
            }
            
            .integration-links {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- Sidebar -->
        <aside class="sidebar">
            <div class="sidebar-logo">
                <h2>EcoGestor</h2>
            </div>
            <ul class="sidebar-menu">
                <li>
                    <a href="#">
                        <div class="icon">
                            <i class="fas fa-home"></i>
                        </div>
                        <span>Dashboard</span>
                    </a>
                </li>
                <li>
                    <a href="#">
                        <div class="icon">
                            <i class="fas fa-chart-line"></i>
                        </div>
                        <span>Gestão de Vendas</span>
                    </a>
                </li>
                <li>
                    <a href="#" class="active">
                        <div class="icon">
                            <i class="fas fa-file-invoice"></i>
                        </div>
                        <span>Emissão de Nota</span>
                    </a>
                </li>
                <li>
                    <a href="#">
                        <div class="icon">
                            <i class="fas fa-calendar-alt"></i>
                        </div>
                        <span>Agendamentos</span>
                    </a>
                </li>
                <li>
                    <a href="#">
                        <div class="icon">
                            <i class="fas fa-tasks"></i>
                        </div>
                        <span>Gestão de Tarefas</span>
                    </a>
                </li>
                <li>
                    <a href="#">
                        <div class="icon">
                            <i class="fas fa-users"></i>
                        </div>
                        <span>CRM e Contatos</span>
                    </a>
                </li>
                <li>
                    <a href="#">
                        <div class="icon">
                            <i class="fas fa-money-bill-wave"></i>
                        </div>
                        <span>Financeiro</span>
                    </a>
                </li>
                <li>
                    <a href="#">
                        <div class="icon">
                            <i class="fas fa-cog"></i>
                        </div>
                        <span>Configurações</span>
                    </a>
                </li>
            </ul>
        </aside>

        <!-- Main Content -->
        <div class="main-content">
            <!-- Topbar -->
            <header class="topbar">
                <div class="topbar-left">
                    <button class="menu-toggle">
                        <i class="fas fa-bars"></i>
                    </button>
                    <h1 class="page-title">Emissão de Notas Fiscais</h1>
                </div>
                <div class="topbar-search">
                    <div class="search-icon">
                        <i class="fas fa-search"></i>
                    </div>
                    <input type="text" placeholder="Pesquisar notas, clientes...">
                </div>
                <div class="topbar-actions">
                    <button class="action-btn">
                        <i class="fas fa-bell"></i>
                        <span class="notification-badge">2</span>
                    </button>
                    <button class="action-btn">
                        <i class="fab fa-whatsapp"></i>
                    </button>
                    <button class="action-btn">
                        <i class="fas fa-envelope"></i>
                    </button>
                    <button class="action-btn">
                        <i class="fas fa-question-circle"></i>
                    </button>
                    <div class="user-profile">
                        <div class="user-avatar">MV</div>
                        <span>Maria Vendedora</span>
                    </div>
                </div>
            </header>

            <!-- Invoices Page -->
            <main class="invoices-page">
                <div class="page-header">
                    <h2>Emissão de Notas Fiscais</h2>
                    <div class="page-actions">
                        <button class="btn-primary">
                            <i class="fas fa-file-invoice"></i> Nova Nota Fiscal
                        </button>
                        <button class="btn-secondary">
                            <i class="fas fa-sync-alt"></i> Sincronizar
                        </button>
                        <button class="btn-secondary">
                            <i class="fas fa-download"></i> Exportar
                        </button>
                    </div>
                </div>

                <!-- Invoices Stats -->
                <div class="invoices-stats">
                    <div class="stat-card">
                        <div class="stat-header">
                            <h3 class="stat-title">Notas do Mês</h3>
                            <div class="stat-icon green">
                                <i class="fas fa-file-invoice"></i>
                            </div>
                        </div>
                        <div class="stat-value">42</div>
                        <div class="stat-trend positive">
                            <i class="fas fa-arrow-up"></i> 8% em relação ao mês anterior
                        </div>
                    </div>
                    <div class="stat-card">
                        <div class="stat-header">
                            <h3 class="stat-title">Valor Total</h3>
                            <div class="stat-icon blue">
                                <i class="fas fa-dollar-sign"></i>
                            </div>
                        </div>
                        <div class="stat-value">R$ 42.580</div>
                        <div class="stat-trend positive">
                            <i class="fas fa-arrow-up"></i> 12% em relação ao mês anterior
                        </div>
                    </div>
                    <div class="stat-card">
                        <div class="stat-header">
                            <h3 class="stat-title">Pendentes</h3>
                            <div class="stat-icon brown">
                                <i class="fas fa-clock"></i>
                            </div>
                        </div>
                        <div class="stat-value">5</div>
                        <div class="stat-trend negative">
                            <i class="fas fa-arrow-down"></i> 2 a menos que ontem
                        </div>
                    </div>
                    <div class="stat-card">
                        <div class="stat-header">
                            <h3 class="stat-title">Canceladas</h3>
                            <div class="stat-icon gold">
                                <i class="fas fa-ban"></i>
                            </div>
                        </div>
                        <div class="stat-value">3</div>
                        <div class="stat-trend positive">
                            <i class="fas fa-arrow-down"></i> 1 a menos que o mês passado
                        </div>
                    </div>
                </div>

                <!-- Invoices Content -->
                <div class="invoices-content">
                    <!-- Left Column -->
                    <div class="left-column">
                        <!-- Invoice Form -->
                        <div class="content-section">
                            <div class="section-header">
                                <h3 class="section-title">Nova Nota Fiscal</h3>
                                <div class="section-actions">
                                    <button><i class="fas fa-history"></i> Histórico</button>
                                    <button><i class="fas fa-save"></i> Salvar Rascunho</button>
                                </div>
                            </div>
                            <form class="invoice-form">
                                <div class="form-group">
                                    <label class="form-label">Tipo de Nota</label>
                                    <select class="form-select">
                                        <option value="nfe">NF-e (Nota Fiscal Eletrônica)</option>
                                        <option value="nfse">NFS-e (Nota Fiscal de Serviços)</option>
                                        <option value="nfce">NFC-e (Nota Fiscal ao Consumidor)</option>
                                    </select>
                                </div>
                                <div class="form-group">
                                    <label class="form-label">Número da Nota</label>
                                    <input type="text" class="form-control" value="AUTO" readonly>
                                </div>
                                <div class="form-group">
                                    <label class="form-label">Série</label>
                                    <input type="text" class="form-control" value="1" readonly>
                                </div>
                                <div class="form-group">
                                    <label class="form-label">Data de Emissão</label>
                                    <input type="date" class="form-control" value="2023-06-15">
                                </div>
                                
                                <div class="form-group full-width">
                                    <label class="form-label">Cliente</label>
                                    <select class="form-select">
                                        <option value="">Selecione um cliente</option>
                                        <option value="1" selected>Ana Silva - Empresa ABC</option>
                                        <option value="2">Pedro Santos - Comércio XYZ</option>
                                        <option value="3">Maria Fernandes - Serviços LTDA</option>
                                        <option value="4">Carlos Almeida - Indústria QRS</option>
                                    </select>
                                </div>
                                
                                <div class="form-group">
                                    <label class="form-label">CPF/CNPJ</label>
                                    <input type="text" class="form-control" value="12.345.678/0001-90" readonly>
                                </div>
                                <div class="form-group">
                                    <label class="form-label">Inscrição Estadual</label>
                                    <input type="text" class="form-control" value="123.456.789.012" readonly>
                                </div>
                                
                                <div class="form-group full-width">
                                    <label class="form-label">Endereço</label>
                                    <input type="text" class="form-control" value="Rua das Flores, 123 - Centro - São Paulo/SP" readonly>
                                </div>
                                
                                <!-- Invoice Items -->
                                <div class="invoice-items full-width">
                                    <div class="section-header">
                                        <h4 class="section-title">Itens da Nota</h4>
                                    </div>
                                    
                                    <div class="items-header">
                                        <span>Descrição</span>
                                        <span>Quantidade</span>
                                        <span>Valor Unit.</span>
                                        <span>Desconto</span>
                                        <span>Total</span>
                                    </div>
                                    
                                    <div class="invoice-item">
                                        <div>Produto A - Descrição detalhada do produto</div>
                                        <div>2</div>
                                        <div>R$ 150,00</div>
                                        <div>R$ 0,00</div>
                                        <div>R$ 300,00</div>
                                    </div>
                                    
                                    <div class="invoice-item">
                                        <div>Serviço B - Descrição do serviço prestado</div>
                                        <div>1</div>
                                        <div>R$ 500,00</div>
                                        <div>R$ 50,00</div>
                                        <div>R$ 450,00</div>
                                    </div>
                                    
                                    <button class="add-item-btn">
                                        <i class="fas fa-plus"></i> Adicionar Item
                                    </button>
                                </div>
                                
                                <!-- Invoice Totals -->
                                <div class="invoice-totals full-width">
                                    <div class="total-row">
                                        <span class="total-label">Subtotal</span>
                                        <span class="total-value">R$ 750,00</span>
                                    </div>
                                    <div class="total-row">
                                        <span class="total-label">Descontos</span>
                                        <span class="total-value">R$ 50,00</span>
                                    </div>
                                    <div class="total-row">
                                        <span class="total-label">ICMS</span>
                                        <span class="total-value">R$ 45,00</span>
                                    </div>
                                    <div class="total-row">
                                        <span class="total-label">PIS/COFINS</span>
                                        <span class="total-value">R$ 25,00</span>
                                    </div>
                                    <div class="total-row grand-total">
                                        <span class="total-label">Total</span>
                                        <span class="total-value">R$ 720,00</span>
                                    </div>
                                </div>
                                
                                <div class="form-actions full-width">
                                    <button type="button" class="btn-secondary">
                                        <i class="fas fa-times"></i> Cancelar
                                    </button>
                                    <button type="button" class="btn-primary">
                                        <i class="fas fa-check"></i> Validar
                                    </button>
                                    <button type="button" class="btn-primary">
                                        <i class="fas fa-paper-plane"></i> Emitir
                                    </button>
                                </div>
                            </form>
                        </div>
                    </div>

                    <!-- Right Column -->
                    <div class="right-column">
                        <!-- Integration Links -->
                        <div class="content-section">
                            <div class="section-header">
                                <h3 class="section-title">Integrações Fiscais</h3>
                                <div class="section-actions">
                                    <button><i class="fas fa-sync-alt"></i> Atualizar</button>
                                </div>
                            </div>
                            <div class="integration-links">
                                <a href="#" class="integration-link">
                                    <i class="fas fa-globe-americas"></i>
                                    <span>Receita Federal</span>
                                </a>
                                <a href="#" class="integration-link">
                                    <i class="fas fa-landmark"></i>
                                    <span>Secretaria da Fazenda Estadual</span>
                                </a>
                                <a href="#" class="integration-link">
                                    <i class="fas fa-city"></i>
                                    <span>Prefeitura Municipal</span>
                                </a>
                                <a href="#" class="integration-link">
                                    <i class="fas fa-search"></i>
                                    <span>Consulta CNPJ/CPF</span>
                                </a>
                            </div>
                        </div>

                        <!-- Recent Invoices -->
                        <div class="content-section">
                            <div class="section-header">
                                <h3 class="section-title">Notas Recentes</h3>
                                <div class="section-actions">
                                    <button><i class="fas fa-ellipsis-h"></i></button>
                                </div>
                            </div>
                            <table class="invoices-table">
                                <thead>
                                    <tr>
                                        <th>Número</th>
                                        <th>Cliente</th>
                                        <th>Valor</th>
                                        <th>Status</th>
                                        <th>Ações</th>
                                    </tr>
                                </thead>
                                <tbody>
                                    <tr>
                                        <td class="invoice-number">NF-00123</td>
                                        <td class="client-name">Ana Silva</td>
                                        <td>R$ 1.240,00</td>
                                        <td><span class="status-badge issued">Emitida</span></td>
                                        <td>
                                            <div class="action-buttons">
                                                <button class="action-btn"><i class="fas fa-eye"></i></button>
                                                <button class="action-btn"><i class="fas fa-print"></i></button>
                                                <button class="action-btn"><i class="fas fa-envelope"></i></button>
                                            </div>
                                        </td>
                                    </tr>
                                    <tr>
                                        <td class="invoice-number">NF-00122</td>
                                        <td class="client-name">Pedro Santos</td>
                                        <td>R$ 3.150,00</td>
                                        <td><span class="status-badge approved">Autorizada</span></td>
                                        <td>
                                            <div class="action-buttons">
                                                <button class="action-btn"><i class="fas fa-eye"></i></button>
                                                <button class="action-btn"><i class="fas fa-print"></i></button>
                                                <button class="action-btn"><i class="fas fa-envelope"></i></button>
                                            </div>
                                        </td>
                                    </tr>
                                    <tr>
                                        <td class="invoice-number">NF-00121</td>
                                        <td class="client-name">Maria Fernandes</td>
                                        <td>R$ 2.890,00</td>
                                        <td><span class="status-badge pending">Pendente</span></td>
                                        <td>
                                            <div class="action-buttons">
                                                <button class="action-btn"><i class="fas fa-eye"></i></button>
                                                <button class="action-btn"><i class="fas fa-edit"></i></button>
                                                <button class="action-btn"><i class="fas fa-times"></i></button>
                                            </div>
                                        </td>
                                    </tr>
                                    <tr>
                                        <td class="invoice-number">NF-00120</td>
                                        <td class="client-name">Carlos Almeida</td>
                                        <td>R$ 4.500,00</td>
                                        <td><span class="status-badge cancelled">Cancelada</span></td>
                                        <td>
                                            <div class="action-buttons">
                                                <button class="action-btn"><i class="fas fa-eye"></i></button>
                                                <button class="action-btn"><i class="fas fa-redo"></i></button>