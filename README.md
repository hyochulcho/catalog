스토리지가 얼마 남지 않음 … 스토리지가 부족하면 파일을 만들거나 수정하거나 업로드할 수 없습니다. 월 ₩2,400에 가족 구성원과 100GB 스토리지를 공유하세요.
1
100%
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="theme-color" content="#F97316">
    <meta name="mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="apple-mobile-web-app-title" content="떡집관리">
    <link rel="manifest" href="#manifest">
    <title>떡집 고객관리 시스템</title>
    <link href="https://cdn.jsdelivr.net/npm/tailwindcss@2.2.19/dist/tailwind.min.css" rel="stylesheet">
    <style>
        * {
            * {
    -webkit-tap-highlight-color: transparent;
}

.nav-tab {
    cursor: pointer;
    touch-action: manipulation;
    -webkit-user-select: none;
    user-select: none;
}

        }
        
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
            background: #FEF3C7;
            touch-action: pan-y;
        }
        
        .tab-content {
            display: none;
            animation: fadeIn 0.3s ease-in;
        }
        
        .tab-content.active {
            display: block;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        .nav-tab {
            transition: all 0.3s ease;
        }
        
        .nav-tab.active {
            background: #F97316;
            color: white;
            font-weight: 600;
        }
        
        input, select, textarea {
            font-size: 16px !important;
        }
        
        .toggle-switch {
            width: 60px;
            height: 32px;
            background: #D1D5DB;
            border-radius: 16px;
            position: relative;
            cursor: pointer;
            transition: background 0.3s;
        }
        
        .toggle-switch.active {
            background: #10B981;
        }
        
        .toggle-switch::after {
            content: '';
            position: absolute;
            width: 28px;
            height: 28px;
            background: white;
            border-radius: 50%;
            top: 2px;
            left: 2px;
            transition: transform 0.3s;
        }
        
        .toggle-switch.active::after {
            transform: translateX(28px);
        }
        
        .customer-card {
            transition: all 0.3s ease;
            cursor: pointer;
        }
        
        .customer-card:active {
            transform: scale(0.98);
        }
        
        .stat-card {
            background: linear-gradient(135deg, #FFF7ED 0%, #FFEDD5 100%);
        }
        
        .delivery-card {
            transition: all 0.3s ease;
        }
        
        .delivery-card.completed {
            opacity: 0.5;
            filter: grayscale(100%);
        }
        
        .delivery-card.unpaid {
            border-left: 4px solid #EF4444;
        }
        
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0,0,0,0.5);
            z-index: 1000;
            animation: fadeIn 0.2s;
            align-items: center;
            justify-content: center;
            padding: 20px;
        }
        
        .modal.show {
            display: flex;
        }
        
        .modal-content {
            background: white;
            border-radius: 12px;
            width: 90%;
            max-width: 600px;
            max-height: 80vh;
            overflow-y: auto;
            animation: slideUp 0.3s ease;
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1);
        }
        
        @keyframes slideUp {
            from { transform: translateY(50px); opacity: 0; }
            to { transform: translateY(0); opacity: 1; }
        }
        
        .badge {
            display: inline-block;
            padding: 6px 12px;
            border-radius: 20px;
            font-size: 13px;
            font-weight: 600;
        }
        
        .badge-success {
            background: #4CAF50;
            color: white;
        }
        
        .badge-danger {
            background: #f44336;
            color: white;
        }
        
        .badge-payment {
            background: #e0e0e0;
            color: #333;
        }
        
        .bar-chart {
            display: flex;
            flex-direction: column;
            gap: 8px;
        }
        
        .bar-item {
            display: flex;
            align-items: center;
            gap: 8px;
        }
        
        .bar {
            height: 24px;
            background: linear-gradient(90deg, #F97316, #FB923C);
            border-radius: 4px;
            transition: width 0.5s ease;
        }
        
        .order-history-card {
            background: white;
            border: 1px solid #E5E7EB;
            border-radius: 12px;
            margin-bottom: 16px;
            overflow: hidden;
            box-shadow: 0 2px 4px rgba(0,0,0,0.05);
        }
        
        .order-history-card-header {
            background: #f5f5f5;
            padding: 12px 16px;
            border-bottom: 1px solid #E5E7EB;
            font-size: 14px;
            color: #666;
        }
        
        .order-history-card-body {
            padding: 16px;
        }
        
        .order-menu-amount {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 12px;
        }
        
        .order-menu {
            font-size: 18px;
            font-weight: 700;
            color: #1f2937;
        }
        
        .order-amount {
            font-size: 20px;
            font-weight: 700;
            color: #F97316;
        }
        
        .order-info-line {
            font-size: 14px;
            color: #666;
            margin-bottom: 6px;
            line-height: 1.6;
        }
        
        .order-badges {
            display: flex;
            gap: 8px;
            margin: 12px 0;
            flex-wrap: wrap;
        }
        
        .order-memo {
            background: #fffbea;
            padding: 10px;
            border-radius: 8px;
            font-size: 14px;
            color: #666;
            font-style: italic;
            margin-top: 12px;
        }
        
        .customer-info-section {
            border-bottom: 2px solid #E5E7EB;
            padding-bottom: 16px;
            margin-bottom: 16px;
        }
        
        .auto-timestamp-display {
            background: #f3f4f6;
            border: 1px solid #d1d5db;
            border-radius: 8px;
            padding: 12px 16px;
            margin-bottom: 20px;
            font-size: 14px;
            color: #4b5563;
        }
        
        .section-divider {
            border-top: 2px solid #e5e7eb;
            margin: 24px 0 16px 0;
            padding-top: 16px;
        }
        
        .quick-search-bar {
            background: #e3f2fd;
            border-radius: 12px;
            padding: 16px;
            margin-bottom: 20px;
            display: flex;
            gap: 8px;
        }
        
        .quick-search-input {
            flex: 1;
            padding: 12px 16px;
            font-size: 16px;
            border: 2px solid #2196F3;
            border-radius: 8px;
            outline: none;
        }
        
        .quick-search-btn {
            padding: 12px 24px;
            background: #2196F3;
            color: white;
            border-radius: 8px;
            font-weight: 600;
            cursor: pointer;
            border: none;
            white-space: nowrap;
        }
        
        .order-status-table {
            width: 100%;
            background: white;
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 2px 4px rgba(0,0,0,0.1);
        }
        
        .order-status-table table {
            width: 100%;
            border-collapse: collapse;
        }
        
        .order-status-table th {
            background: #374151;
            color: white;
            padding: 12px 8px;
            font-size: 14px;
            font-weight: 600;
            text-align: left;
            position: sticky;
            top: 0;
            z-index: 10;
        }
        
        .order-status-table td {
            padding: 12px 8px;
            font-size: 14px;
            border-bottom: 1px solid #E5E7EB;
        }
        
        .order-status-table tbody tr:nth-child(even) {
            background: #F9FAFB;
        }
        
        .order-status-table tbody tr:hover {
            background: #FEF3C7;
            cursor: pointer;
        }
        
        .table-container {
            overflow-x: auto;
            max-height: 600px;
            overflow-y: auto;
        }
        
        .print-title {
            display: none;
        }
        
        .action-button {
            padding: 8px 16px;
            border-radius: 8px;
            font-weight: 600;
            font-size: 14px;
            border: none;
            cursor: pointer;
            transition: all 0.3s;
            min-height: 44px;
        }
        
        .btn-sms {
            background: #2196F3;
            color: white;
        }
        
        .btn-sms:hover {
            background: #1976D2;
        }
        
        .btn-kakao {
            background: #FFD700;
            color: #333;
        }
        
        .btn-kakao:hover {
            background: #FFC700;
        }
        
        .btn-detail {
            background: #6B7280;
            color: white;
        }
        
        .btn-detail:hover {
            background: #4B5563;
        }
        
        .filter-section {
            background: #e3f2fd;
            border-radius: 12px;
            padding: 16px;
            margin-bottom: 16px;
        }
        
        .customer-select-card {
            background: white;
            border: 2px solid #e5e7eb;
            border-radius: 12px;
            padding: 12px;
            margin-bottom: 12px;
            transition: all 0.3s;
        }
        
        .customer-select-card.selected {
            background: #e8f5e9;
            border-color: #4CAF50;
        }
        
        .template-button {
            padding: 8px 16px;
            background: #F97316;
            color: white;
            border-radius: 8px;
            font-size: 14px;
            border: none;
            cursor: pointer;
            margin-right: 8px;
            margin-bottom: 8px;
        }
        
        /* 주문자/받는사람 섹션 스타일 */
        .info-section {
            background: #f8fafc;
            border: 2px solid #e2e8f0;
            border-radius: 12px;
            padding: 16px;
            margin-bottom: 16px;
        }
        
        .info-section-title {
            font-size: 16px;
            font-weight: 700;
            color: #1e293b;
            margin-bottom: 16px;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        
        .same-as-orderer-checkbox {
            background: #dbeafe;
            border: 2px solid #3b82f6;
            border-radius: 8px;
            padding: 12px 16px;
            margin-bottom: 16px;
            display: flex;
            align-items: center;
            gap: 10px;
            cursor: pointer;
            transition: all 0.2s;
        }
        
        .same-as-orderer-checkbox:hover {
            background: #bfdbfe;
        }
        
        .same-as-orderer-checkbox input[type="checkbox"] {
            width: 20px;
            height: 20px;
            cursor: pointer;
        }
        
        .same-as-orderer-checkbox label {
            font-weight: 600;
            color: #1e40af;
            cursor: pointer;
            user-select: none;
        }
        
        .disabled-input {
            background: #e5e7eb !important;
            color: #6b7280 !important;
            cursor: not-allowed;
        }
        
        @media print {
            body {
                background: white;
            }
            
            .no-print,
            nav,
            .tabs,
            .nav-tab,
            header,
            .quick-search-bar,
            .date-filter,
            button,
            .print-buttons {
                display: none !important;
            }
            
            .print-title {
                display: block !important;
                font-size: 20px;
                font-weight: bold;
                text-align: center;
                margin-bottom: 20px;
                color: black;
            }
            
            .order-status-table {
                box-shadow: none;
            }
            
            .order-status-table th {
                background: #374151 !important;
                color: white !important;
                -webkit-print-color-adjust: exact;
                print-color-adjust: exact;
            }
            
            .order-status-table table {
                page-break-inside: auto;
            }
            
            .order-status-table tr {
                page-break-inside: avoid;
                page-break-after: auto;
            }
            
            @page {
                size: A4 landscape;
                margin: 15mm;
            }
        }
        
        @media (max-width: 768px) {
            .order-status-table {
                font-size: 12px;
            }
            .order-status-table th,
            .order-status-table td {
                padding: 8px 4px;
            }
        }
    </style>
</head>
<body class="pb-20">
    <!-- 헤더 -->
    <header class="bg-gradient-to-r from-orange-500 to-orange-600 text-white p-4 shadow-lg sticky top-0 z-50">
        <h1 class="text-2xl font-bold text-center">🍡 떡집 고객관리</h1>
    </header>

    <!-- 탭 네비게이션 -->
    <nav class="bg-white shadow-md sticky top-16 z-40 no-print">
        <div class="flex overflow-x-auto">
            <button class="nav-tab active flex-1 py-3 px-2 text-sm whitespace-nowrap" onclick="switchTab('order')">
                📝 주문입력
            </button>
            <button class="nav-tab flex-1 py-3 px-2 text-sm whitespace-nowrap" onclick="switchTab('customers')">
                👥 고객검색
            </button>
            <button class="nav-tab flex-1 py-3 px-2 text-sm whitespace-nowrap" onclick="switchTab('delivery')">
                🚚 오늘배송
            </button>
            <button class="nav-tab flex-1 py-3 px-2 text-sm whitespace-nowrap" onclick="switchTab('status')">
                📋 주문현황
            </button>
            <button class="nav-tab flex-1 py-3 px-2 text-sm whitespace-nowrap" onclick="switchTab('message')">
                💬 문자발송
            </button>
            <button class="nav-tab flex-1 py-3 px-2 text-sm whitespace-nowrap" onclick="switchTab('stats')">
                📊 통계
            </button>
            <button class="nav-tab flex-1 py-3 px-2 text-sm whitespace-nowrap" onclick="switchTab('settings')">
                ⚙️ 설정
            </button>
        </div>
    </nav>

    <!-- 메인 컨텐츠 -->
    <main class="container mx-auto p-4 max-w-4xl">
        <!-- 주문 입력 탭 -->
        <div id="tab-order" class="tab-content active">
            <!-- 빠른 검색 바 -->
            <div class="quick-search-bar">
                <input type="tel" id="quickSearch" class="quick-search-input" 
                    placeholder="🔍 전화번호로 빠른 검색 (끝 4자리만 입력 가능)"
                    oninput="quickSearchCustomer(this.value)"
                    onkeypress="if(event.key==='Enter') quickSearchCustomer(this.value)">
                <button class="quick-search-btn" onclick="quickSearchCustomer(document.getElementById('quickSearch').value)">
                    검색
                </button>
            </div>
            
            <div class="bg-white rounded-xl shadow-lg p-6 mb-4">
                <h2 class="text-xl font-bold text-orange-600 mb-4">📝 새 주문 등록</h2>
                
                <!-- 주문 접수일시 자동 표시 -->
                <div class="auto-timestamp-display">
                    📅 주문 접수일시: <span id="currentTimestamp" class="font-semibold"></span>
                </div>
                
                <!-- 주문자 정보 섹션 -->
                <div class="info-section">
                    <div class="info-section-title">
                        👤 주문자 정보
                    </div>
                    
                    <!-- 전화번호 검색 -->
                    <div class="mb-4">
                        <label class="block text-sm font-semibold text-gray-700 mb-2">전화번호 *</label>
                        <input type="tel" id="ordererPhone" 
                            class="w-full p-4 text-lg border-2 border-orange-300 rounded-lg focus:border-orange-500 focus:outline-none"
                            placeholder="010-1234-5678"
                            oninput="searchCustomer(this.value); syncIfSameAsOrderer();">
                        <div id="customerInfo" class="mt-2"></div>
                    </div>

                    <!-- 고객 이름 -->
                    <div class="mb-4">
                        <label class="block text-sm font-semibold text-gray-700 mb-2">이름 *</label>
                        <input type="text" id="ordererName" 
                            class="w-full p-4 text-lg border-2 border-gray-300 rounded-lg focus:border-orange-500 focus:outline-none"
                            placeholder="주문자 이름"
                            oninput="syncIfSameAsOrderer()">
                    </div>

                    <!-- 주문자 주소 -->
                    <div class="mb-4">
                        <label class="block text-sm font-semibold text-gray-700 mb-2">주소</label>
                        <input type="text" id="ordererAddress" 
                            class="w-full p-4 text-lg border-2 border-gray-300 rounded-lg focus:border-orange-500 focus:outline-none"
                            placeholder="주문자 주소"
                            oninput="syncIfSameAsOrderer()">
                    </div>
                </div>

                <!-- 받는 사람 정보 섹션 -->
                <div class="info-section">
                    <div class="info-section-title">
                        📦 받는 사람 정보
                    </div>
                    
                    <!-- 주문자와 동일 체크박스 -->
                    <div class="same-as-orderer-checkbox">
                      <input type="checkbox" id="sameAsOrderer" onchange="toggleSameAsOrderer()">

                        <label for="sameAsOrderer">주문자와 동일</label>
                    </div>
                    
                    <div class="mb-4">
                        <label class="block text-sm font-semibold text-gray-700 mb-2">이름 *</label>
                        <input type="text" id="receiverName" 
                            class="w-full p-4 text-lg border-2 border-gray-300 rounded-lg focus:border-orange-500 focus:outline-none"
                            placeholder="받는 사람 이름">
                    </div>
                    
                    <div class="mb-4">
                        <label class="block text-sm font-semibold text-gray-700 mb-2">전화번호 *</label>
                        <input type="tel" id="receiverPhone" 
                            class="w-full p-4 text-lg border-2 border-gray-300 rounded-lg focus:border-orange-500 focus:outline-none"
                            placeholder="010-1234-5678">
                    </div>

                    <div class="mb-4">
                        <label class="block text-sm font-semibold text-gray-700 mb-2">배송 주소 *</label>
                        <div class="flex gap-2">
                            <input type="text" id="receiverAddress" 
                                class="flex-1 p-4 text-lg border-2 border-gray-300 rounded-lg focus:border-orange-500 focus:outline-none"
                                placeholder="배송받을 주소">
                            <button onclick="loadPreviousAddresses()" 
                                class="px-4 py-2 bg-orange-100 text-orange-700 rounded-lg font-semibold whitespace-nowrap">
                                이전 주소
                            </button>
                        </div>
                    </div>
                </div>

                <!-- 주문 정보 -->
                <div class="section-divider">
                    <h3 class="text-lg font-semibold text-gray-800 mb-3">📦 주문 정보</h3>
                    
                    <div class="mb-4">
                        <label class="block text-sm font-semibold text-gray-700 mb-2">유입경로 *</label>
                        <select id="source" onchange="handleSourceChange()" class="w-full p-4 text-lg border-2 border-gray-300 rounded-lg focus:border-orange-500 focus:outline-none">
                        </select>
                        <input type="text" id="customSource" style="display:none;" 
                            class="w-full p-4 text-lg border-2 border-orange-300 rounded-lg focus:border-orange-500 focus:outline-none mt-2"
                            placeholder="유입경로를 직접 입력하세요">
                    </div>

                    <div class="mb-4">
                        <label class="block text-sm font-semibold text-gray-700 mb-2">주문내용 *</label>
                        <select id="menu" onchange="handleMenuChange()" class="w-full p-4 text-lg border-2 border-gray-300 rounded-lg focus:border-orange-500 focus:outline-none">
                        </select>
                        <input type="text" id="customMenu" style="display:none;" 
                            class="w-full p-4 text-lg border-2 border-orange-300 rounded-lg focus:border-orange-500 focus:outline-none mt-2"
                            placeholder="메뉴를 직접 입력하세요">
                    </div>

                    <div class="mb-4">
                        <label class="block text-sm font-semibold text-gray-700 mb-2">주문금액 *</label>
                        <input type="number" id="amount" 
                            class="w-full p-4 text-lg border-2 border-gray-300 rounded-lg focus:border-orange-500 focus:outline-none"
                            placeholder="예: 35000" step="1000">
                    </div>
                </div>

                <!-- 배송 정보 -->
                <div class="section-divider">
                    <h3 class="text-lg font-semibold text-gray-800 mb-3">🚚 배송 정보</h3>
                    
                    <div class="grid grid-cols-2 gap-4 mb-4">
                        <div>
                            <label class="block text-sm font-semibold text-gray-700 mb-2">배송날짜 *</label>
                            <input type="date" id="deliveryDate" 
                                class="w-full p-4 text-lg border-2 border-orange-300 rounded-lg focus:border-orange-500 focus:outline-none">
                        </div>
                        <div>
                            <label class="block text-sm font-semibold text-gray-700 mb-2">배송시간 *</label>
                            <select id="deliveryTime" class="w-full p-4 text-lg border-2 border-orange-300 rounded-lg focus:border-orange-500 focus:outline-none">
                            </select>
                        </div>
                    </div>
                </div>

                <!-- 결제 정보 -->
                <div class="section-divider">
                    <h3 class="text-lg font-semibold text-gray-800 mb-3">💳 결제 정보</h3>
                    
                    <div class="mb-4">
                        <label class="block text-sm font-semibold text-gray-700 mb-2">결제여부</label>
                        <div class="flex items-center gap-3">
                            <div class="toggle-switch active" id="paymentToggle" onclick="togglePayment()"></div>
                            <span id="paymentLabel" class="text-lg font-semibold text-green-600">완료</span>
                        </div>
                    </div>

                    <div class="mb-4">
                        <label class="block text-sm font-semibold text-gray-700 mb-2">결제수단 *</label>
                        <select id="paymentMethod" class="w-full p-4 text-lg border-2 border-gray-300 rounded-lg focus:border-orange-500 focus:outline-none">
                        </select>
                    </div>

                    <div class="mb-4">
                        <label class="block text-sm font-semibold text-gray-700 mb-2">메모</label>
                        <textarea id="memo" rows="3"
                            class="w-full p-4 text-lg border-2 border-gray-300 rounded-lg focus:border-orange-500 focus:outline-none"
                            placeholder="특이사항을 입력하세요"></textarea>
                    </div>
                </div>

                <button onclick="saveOrder()" 
                    class="w-full py-5 bg-gradient-to-r from-orange-500 to-orange-600 text-white text-xl font-bold rounded-lg shadow-lg hover:shadow-xl transition-all">
                    ✅ 주문 저장
                </button>
            </div>
        </div>

        <!-- 고객 검색 탭 -->
        <div id="tab-customers" class="tab-content">
            <div class="bg-white rounded-xl shadow-lg p-4 mb-4">
                <input type="text" id="customerSearch" 
                    class="w-full p-4 text-lg border-2 border-orange-300 rounded-lg focus:border-orange-500 focus:outline-none"
                    placeholder="🔍 이름 또는 전화번호로 검색"
                    oninput="filterCustomers(this.value)">
            </div>
            <div id="customerList"></div>
        </div>

        <!-- 오늘 배송 탭 -->
        <div id="tab-delivery" class="tab-content">
            <div class="bg-white rounded-xl shadow-lg p-4 mb-4">
                <div class="flex justify-between items-center">
                    <h2 class="text-xl font-bold text-orange-600">📅 <span id="todayDate"></span></h2>
                    <label class="flex items-center gap-2 cursor-pointer">
                        <input type="checkbox" id="hideCompleted" onchange="renderDeliveries()" class="w-5 h-5">
                        <span class="text-sm font-semibold">완료 숨기기</span>
                    </label>
                </div>
            </div>
            <div id="deliveryList"></div>
        </div>

        <!-- 주문현황 탭 -->
        <div id="tab-status" class="tab-content">
            <div class="bg-white rounded-xl shadow-lg p-4 mb-4 no-print date-filter">
                <h2 class="text-xl font-bold text-orange-600 mb-4">📋 주문 조회</h2>
                <div class="grid grid-cols-2 gap-3 mb-3">
                    <div>
                        <label class="block text-sm font-semibold text-gray-700 mb-1">시작 날짜</label>
                        <input type="date" id="statusStartDate" 
                            class="w-full p-3 text-base border-2 border-gray-300 rounded-lg focus:border-orange-500 focus:outline-none">
                    </div>
                    <div>
                        <label class="block text-sm font-semibold text-gray-700 mb-1">종료 날짜</label>
                        <input type="date" id="statusEndDate" 
                            class="w-full p-3 text-base border-2 border-gray-300 rounded-lg focus:border-orange-500 focus:outline-none">
                    </div>
                </div>
                <div class="grid grid-cols-2 gap-2">
                    <button onclick="loadOrderStatus()" 
                        class="py-3 bg-blue-500 text-white font-semibold rounded-lg">
                        조회
                    </button>
                    <button onclick="loadAllOrderStatus()" 
                        class="py-3 bg-gray-500 text-white font-semibold rounded-lg">
                        전체 조회
                    </button>
                </div>
            </div>

            <!-- 요약 정보 -->
            <div id="statusSummary" class="grid grid-cols-2 gap-3 mb-4"></div>

            <!-- 인쇄 제목 (평상시 숨김) -->
            <div class="print-title" id="printTitle"></div>

            <!-- 테이블 -->
            <div class="bg-white rounded-xl shadow-lg overflow-hidden mb-4">
                <div class="table-container" id="statusTableContainer"></div>
            </div>

            <!-- 버튼 -->
            <div class="grid grid-cols-2 gap-3 no-print print-buttons">
                <button onclick="printOrderStatus()" 
                    class="py-4 bg-green-500 text-white text-lg font-bold rounded-lg">
                    📄 인쇄하기
                </button>
                <button onclick="exportOrderStatusCSV()" 
                    class="py-4 bg-blue-500 text-white text-lg font-bold rounded-lg">
                    💾 엑셀 다운로드
                </button>
            </div>
        </div>

        <!-- 문자 발송 탭 -->
        <div id="tab-message" class="tab-content">
            <div class="filter-section">
                <h2 class="text-xl font-bold text-gray-800 mb-4">📱 문자 발송</h2>
                
                <div class="mb-3">
                    <label class="flex items-center gap-2 cursor-pointer">
                        <input type="checkbox" id="filterAll" onchange="handleFilterChange()" class="w-5 h-5">
                        <span class="font-semibold">전체 고객</span>
                    </label>
                </div>
                
                <div class="mb-3">
                    <label class="block text-sm font-semibold text-gray-700 mb-1">🔍 유입경로</label>
                    <select id="filterSource" class="w-full p-3 border-2 border-gray-300 rounded-lg">
                        <option value="">전체</option>
                    </select>
                </div>
                
                <div class="mb-3">
                    <label class="block text-sm font-semibold text-gray-700 mb-1">📍 주소 검색</label>
                    <input type="text" id="filterAddress" 
                        class="w-full p-3 border-2 border-gray-300 rounded-lg"
                        placeholder="예: 강남구, 서울, 명일로...">
                </div>
                
                <div class="grid grid-cols-2 gap-3 mb-3">
                    <div>
                        <label class="block text-sm font-semibold text-gray-700 mb-1">📅 시작일</label>
                        <input type="date" id="filterStartDate" class="w-full p-3 border-2 border-gray-300 rounded-lg">
                    </div>
                    <div>
                        <label class="block text-sm font-semibold text-gray-700 mb-1">📅 종료일</label>
                        <input type="date" id="filterEndDate" class="w-full p-3 border-2 border-gray-300 rounded-lg">
                    </div>
                </div>
                
                <div class="mb-3">
                    <label class="flex items-center gap-2 cursor-pointer">
                        <input type="checkbox" id="filterVIP" class="w-5 h-5">
                        <span class="font-semibold">👑 VIP만 (3회 이상 주문)</span>
                    </label>
                </div>
                
                <div class="grid grid-cols-2 gap-2">
                    <button onclick="applyMessageFilters()" 
                        class="py-3 bg-blue-500 text-white font-semibold rounded-lg">
                        🔍 필터 적용
                    </button>
                    <button onclick="resetMessageFilters()" 
                        class="py-3 bg-gray-500 text-white font-semibold rounded-lg">
                        🔄 초기화
                    </button>
                </div>
            </div>

            <!-- 선택된 고객 목록 -->
            <div class="bg-white rounded-xl shadow-lg p-4 mb-4">
                <div class="flex justify-between items-center mb-3">
                    <h3 class="font-bold text-lg">선택된 고객: <span id="selectedCount">0</span>명</h3>
                    <div class="flex gap-2">
                        <button onclick="selectAllCustomers()" class="text-sm bg-green-500 text-white px-3 py-1 rounded">
                            전체 선택
                        </button>
                        <button onclick="deselectAllCustomers()" class="text-sm bg-gray-500 text-white px-3 py-1 rounded">
                            전체 해제
                        </button>
                    </div>
                </div>
                <div id="messageCustomerList"></div>
            </div>

            <!-- 메시지 템플릿 및 액션 -->
            <div class="bg-white rounded-xl shadow-lg p-4 mb-4">
                <h3 class="font-bold text-lg mb-3">📝 메시지 템플릿</h3>
                <div class="mb-3">
                    <button class="template-button" onclick="selectTemplate('신메뉴')">신메뉴</button>
                    <button class="template-button" onclick="selectTemplate('명절')">명절</button>
                    <button class="template-button" onclick="selectTemplate('감사')">감사</button>
                    <button class="template-button" onclick="addNewTemplate()">+ 새로 만들기</button>
                </div>
                
                <div class="mb-3">
                    <label class="block text-sm font-semibold text-gray-700 mb-1">미리보기</label>
                    <textarea id="messagePreview" rows="4" 
                        class="w-full p-3 border-2 border-gray-300 rounded-lg bg-gray-50"
                        readonly></textarea>
                    <div class="text-sm text-gray-600 mt-1">
                        글자수: <span id="messageLength">0</span>자 (90byte 제한 권장)
                    </div>
                </div>
                
                <div class="mb-3">
                    <label class="block text-sm font-semibold text-gray-700 mb-2">전화번호 복사 형식</label>
                    <div class="flex gap-3">
                        <label class="flex items-center gap-2 cursor-pointer">
                            <input type="radio" name="copyFormat" value="comma" checked class="w-4 h-4">
                            <span class="text-sm">쉼표 구분</span>
                        </label>
                        <label class="flex items-center gap-2 cursor-pointer">
                            <input type="radio" name="copyFormat" value="newline" class="w-4 h-4">
                            <span class="text-sm">줄바꿈</span>
                        </label>
                    </div>
                </div>
                
                <div class="grid grid-cols-1 gap-2">
                    <button onclick="copyPhoneNumbers()" 
                        class="py-4 bg-gray-700 text-white text-lg font-bold rounded-lg">
                        📋 전화번호 복사
                    </button>
                    <button onclick="openSMSApp()" 
                        class="py-4 bg-blue-500 text-white text-lg font-bold rounded-lg">
                        📱 문자앱 열기
                    </button>
                    <button onclick="openKakaoGroup()" 
                        class="py-4 bg-yellow-400 text-gray-800 text-lg font-bold rounded-lg">
                        💬 단체 카톡
                    </button>
                </div>
            </div>
        </div>

        <!-- 통계 탭 -->
        <div id="tab-stats" class="tab-content">
            <div class="grid grid-cols-2 gap-4 mb-4">
                <div class="stat-card rounded-xl shadow-lg p-4">
                    <div class="text-sm text-gray-600 mb-1">총 주문</div>
                    <div class="text-2xl font-bold text-orange-600" id="statOrders">0</div>
                </div>
                <div class="stat-card rounded-xl shadow-lg p-4">
                    <div class="text-sm text-gray-600 mb-1">총 매출</div>
                    <div class="text-2xl font-bold text-orange-600" id="statRevenue">0원</div>
                </div>
                <div class="stat-card rounded-xl shadow-lg p-4">
                    <div class="text-sm text-gray-600 mb-1">결제완료</div>
                    <div class="text-2xl font-bold text-green-600" id="statPaid">0</div>
                </div>
                <div class="stat-card rounded-xl shadow-lg p-4">
                    <div class="text-sm text-gray-600 mb-1">미완료</div>
                    <div class="text-2xl font-bold text-red-600" id="statUnpaid">0</div>
                </div>
            </div>

            <div class="bg-white rounded-xl shadow-lg p-6 mb-4">
                <h3 class="text-lg font-bold text-gray-800 mb-4">🏆 인기 메뉴 TOP 5</h3>
                <div id="menuChart" class="bar-chart"></div>
            </div>

            <div class="bg-white rounded-xl shadow-lg p-6">
                <h3 class="text-lg font-bold text-gray-800 mb-4">📊 유입경로 분석</h3>
                <div id="sourceChart" class="bar-chart"></div>
            </div>
        </div>

        <!-- 설정 탭 -->
        <div id="tab-settings" class="tab-content">
            <div class="bg-white rounded-xl shadow-lg p-6 mb-4">
                <h3 class="text-lg font-bold text-gray-800 mb-4">🍡 메뉴 관리</h3>
                <div id="menuList" class="mb-3"></div>
                <button onclick="addMenu()" class="w-full py-3 bg-orange-500 text-white font-semibold rounded-lg">
                    + 메뉴 추가
                </button>
            </div>

            <div class="bg-white rounded-xl shadow-lg p-6 mb-4">
                <h3 class="text-lg font-bold text-gray-800 mb-4">📍 유입경로 관리</h3>
                <div id="sourceList" class="mb-3"></div>
                <button onclick="addSource()" class="w-full py-3 bg-orange-500 text-white font-semibold rounded-lg">
                    + 경로 추가
                </button>
            </div>

            <div class="bg-white rounded-xl shadow-lg p-6">
                <h3 class="text-lg font-bold text-gray-800 mb-4">💾 데이터 관리</h3>
                <button onclick="backupData()" class="w-full py-3 mb-2 bg-green-500 text-white font-semibold rounded-lg">
                    📥 데이터 백업
                </button>
                <button onclick="document.getElementById('restoreFile').click()" class="w-full py-3 mb-2 bg-blue-500 text-white font-semibold rounded-lg">
                    📤 데이터 불러오기
                </button>
                <input type="file" id="restoreFile" accept=".json" style="display:none" onchange="restoreData(event)">
                <button onclick="deleteAllData()" class="w-full py-3 bg-red-500 text-white font-semibold rounded-lg">
                    🗑️ 전체 데이터 삭제
                </button>
            </div>
        </div>
    </main>

    <!-- 모달 -->
    <div id="modal" class="modal" onclick="closeModal(event)">
        <div class="modal-content" onclick="event.stopPropagation()">
            <div id="modalBody"></div>
        </div>
    </div>

    <script>
        let currentStatusOrders = [];
        let filteredCustomers = [];
        let selectedCustomers = new Set();
        
        // 현재 시간 표시 업데이트
        function updateCurrentTimestamp() {
            const now = new Date();
            const formatted = formatDateTimeKorean(now);
            const timestampEl = document.getElementById('currentTimestamp');
            if (timestampEl) {
                timestampEl.textContent = formatted;
            }
        }

        // 한국 날짜/시간 포맷
        function formatDateTimeKorean(date) {
            const d = new Date(date);
            const year = d.getFullYear();
            const month = String(d.getMonth() + 1).padStart(2, '0');
            const day = String(d.getDate()).padStart(2, '0');
            const hours = d.getHours();
            const minutes = String(d.getMinutes()).padStart(2, '0');
            const seconds = String(d.getSeconds()).padStart(2, '0');
            const ampm = hours >= 12 ? '오후' : '오전';
            const displayHours = hours % 12 || 12;
            
            return `${year}-${month}-${day} ${ampm} ${displayHours}:${minutes}:${seconds}`;
        }

        undefined
        
        // 주문자와 동일 체크 시 실시간 동기화
        function syncIfSameAsOrderer() {
            const checkbox = document.getElementById('sameAsOrderer');
            if (checkbox.checked) {
                document.getElementById('receiverName').value = document.getElementById('ordererName').value;
                document.getElementById('receiverPhone').value = document.getElementById('ordererPhone').value;
                document.getElementById('receiverAddress').value = document.getElementById('ordererAddress').value;
            }
        }
// 주문자와 동일 체크박스 토글
function toggleSameAsOrderer() {
    const checkbox = document.getElementById('sameAsOrderer');
    
    const receiverName = document.getElementById('receiverName');
    const receiverPhone = document.getElementById('receiverPhone');
    const receiverAddress = document.getElementById('receiverAddress');
    
    if (checkbox.checked) {
        receiverName.value = document.getElementById('ordererName').value;
        receiverPhone.value = document.getElementById('ordererPhone').value;
        receiverAddress.value = document.getElementById('ordererAddress').value;
        
        receiverName.disabled = true;
        receiverPhone.disabled = true;
        receiverAddress.disabled = true;
        
        receiverName.classList.add('disabled-input');
        receiverPhone.classList.add('disabled-input');
        receiverAddress.classList.add('disabled-input');
    } else {
        receiverName.disabled = false;
        receiverPhone.disabled = false;
        receiverAddress.disabled = false;
        
        receiverName.classList.remove('disabled-input');
        receiverPhone.classList.remove('disabled-input');
        receiverAddress.classList.remove('disabled-input');
    }
}

        // 초기 데이터 설정
        function initializeData() {
            const orders = JSON.parse(localStorage.getItem('orders') || '[]');
            let needsMigration = false;
            
            orders.forEach(order => {
                if (!order.orderDate) {
                    order.orderDate = order.timestamp;
                    needsMigration = true;
                }
                // 기존 데이터 마이그레이션: 주문자/받는사람 분리
                if (!order.ordererName && order.name) {
                    order.ordererName = order.name;
                    order.ordererPhone = order.phone;
                    order.ordererAddress = order.address || '';
                    order.receiverName = order.name;
                    order.receiverPhone = order.phone;
                    order.receiverAddress = order.deliveryAddress || '';
                    needsMigration = true;
                }
            });
            
            if (needsMigration) {
                localStorage.setItem('orders', JSON.stringify(orders));
            }
            
            if (orders.length === 0) {
                const exampleOrder = {
                    id: Date.now(),
                    timestamp: new Date().toISOString(),
                    orderDate: new Date().toISOString(),
                    // 주문자 정보
                    ordererName: '김떡순',
                    ordererPhone: '010-1234-5678',
                    ordererAddress: '서울시 강남구 테헤란로 123',
                    // 받는 사람 정보
                    receiverName: '김떡순',
                    receiverPhone: '010-1234-5678',
                    receiverAddress: '서울시 강남구 테헤란로 123',
                    // 기존 호환성을 위한 필드
                    phone: '010-1234-5678',
                    name: '김떡순',
                    address: '서울시 강남구 테헤란로 123',
                    deliveryAddress: '서울시 강남구 테헤란로 123',
                    source: '지인소개',
                    menu: '인절미',
                    amount: 35000,
                    deliveryDate: new Date().toISOString().split('T')[0],
                    deliveryTime: '14시',
                    paymentStatus: '완료',
                    paymentMethod: '현금',
                    memo: '급하다고 하심'
                };
                localStorage.setItem('orders', JSON.stringify([exampleOrder]));
            }

            if (!localStorage.getItem('menus')) {
                const menus = ['인절미', '전찰시루', '마구설기', '송편', '절편', '바람떡', '가래떡', '모시송편', '꿀떡'];
                localStorage.setItem('menus', JSON.stringify(menus));
            }

            if (!localStorage.getItem('sources')) {
                const sources = ['지인소개', '당근', '네이버', '쿠팡', '전화', '기존고객', '직접입력'];
                localStorage.setItem('sources', JSON.stringify(sources));
            }

            if (!localStorage.getItem('deliveryTimes')) {
                const times = [];
                for (let i = 9; i <= 21; i++) {
                    times.push(i.toString().padStart(2, '0') + '시');
                }
                localStorage.setItem('deliveryTimes', JSON.stringify(times));
            }

            if (!localStorage.getItem('paymentMethods')) {
                const methods = ['현금', '계좌이체', '카드'];
                localStorage.setItem('paymentMethods', JSON.stringify(methods));
            }
            
            if (!localStorage.getItem('messageTemplates')) {
                const templates = {
                    '신메뉴': '[떡집] 새로운 떡 메뉴가 출시되었습니다! 지금 주문하시면 10% 할인!',
                    '명절': '[떡집] 명절 떡 예약 받습니다. 미리 주문하세요!',
                    '감사': '[떡집] 항상 이용해주셔서 감사합니다.'
                };
                localStorage.setItem('messageTemplates', JSON.stringify(templates));
            }
        }

        // 데이터 가져오기
        function getOrders() {
            return JSON.parse(localStorage.getItem('orders') || '[]');
        }

        function getMenus() {
            return JSON.parse(localStorage.getItem('menus') || '[]');
        }

        function getSources() {
            return JSON.parse(localStorage.getItem('sources') || '[]');
        }

        function getDeliveryTimes() {
            return JSON.parse(localStorage.getItem('deliveryTimes') || '[]');
        }

        function getPaymentMethods() {
            return JSON.parse(localStorage.getItem('paymentMethods') || '[]');
        }
        
        function getMessageTemplates() {
            return JSON.parse(localStorage.getItem('messageTemplates') || '{}');
        }

        // 고객 데이터 생성
        function generateCustomers() {
            const orders = getOrders();
            const customers = {};

            orders.forEach(order => {
                const phone = order.ordererPhone || order.phone;
                const name = order.ordererName || order.name;
                
                if (!customers[phone]) {
                    customers[phone] = {
                        phone: phone,
                        name: name,
                        addresses: [],
                        receiverAddresses: [],
                        orderCount: 0,
                        totalAmount: 0,
                        firstOrderDate: order.orderDate || order.timestamp,
                        lastOrderDate: order.orderDate || order.timestamp,
                        lastAddress: order.ordererAddress || order.address,
                        lastDeliveryAddress: order.receiverAddress || order.deliveryAddress
                    };
                }

                const customer = customers[phone];
                customer.orderCount++;
                customer.totalAmount += order.amount;
                
                const receiverAddr = order.receiverAddress || order.deliveryAddress;
                if (receiverAddr && !customer.receiverAddresses.includes(receiverAddr)) {
                    customer.receiverAddresses.push(receiverAddr);
                }
                
                // 기존 addresses 배열도 유지 (호환성)
                if (receiverAddr && !customer.addresses.includes(receiverAddr)) {
                    customer.addresses.push(receiverAddr);
                }
                
                const orderDate = order.orderDate || order.timestamp;
                if (new Date(orderDate) > new Date(customer.lastOrderDate)) {
                    customer.lastOrderDate = orderDate;
                    customer.lastAddress = order.ordererAddress || order.address;
                    customer.lastDeliveryAddress = order.receiverAddress || order.deliveryAddress;
                }
                
                if (new Date(orderDate) < new Date(customer.firstOrderDate)) {
                    customer.firstOrderDate = orderDate;
                }
            });

            return Object.values(customers);
        }

        // 유입경로 변경 처리
        function handleSourceChange() {
            const sourceSelect = document.getElementById('source');
            const customSourceInput = document.getElementById('customSource');
            
            if (sourceSelect.value === '직접입력') {
                customSourceInput.style.display = 'block';
                customSourceInput.focus();
            } else {
                customSourceInput.style.display = 'none';
                customSourceInput.value = '';
            }
        }

        // 메뉴 변경 처리
        function handleMenuChange() {
            const menuSelect = document.getElementById('menu');
            const customMenuInput = document.getElementById('customMenu');
            
            if (menuSelect.value === '직접입력') {
                customMenuInput.style.display = 'block';
                customMenuInput.focus();
            } else {
                customMenuInput.style.display = 'none';
                customMenuInput.value = '';
            }
        }

        // 폼 초기화
        function populateSelects() {
            const menus = getMenus();
            const sources = getSources();
            const times = getDeliveryTimes();
            const methods = getPaymentMethods();

            const menuSelect = document.getElementById('menu');
            menuSelect.innerHTML = '<option value="">선택하세요</option>' + 
                menus.map(m => `<option value="${m}">${m}</option>`).join('') +
                '<option value="직접입력">직접입력</option>';

            const sourceSelect = document.getElementById('source');
            sourceSelect.innerHTML = '<option value="">선택하세요</option>' + 
                sources.map(s => `<option value="${s}">${s}</option>`).join('');
            
            const filterSourceSelect = document.getElementById('filterSource');
            if (filterSourceSelect) {
                filterSourceSelect.innerHTML = '<option value="">전체</option>' + 
                    sources.filter(s => s !== '직접입력').map(s => `<option value="${s}">${s}</option>`).join('');
            }

            const timeSelect = document.getElementById('deliveryTime');
            timeSelect.innerHTML = '<option value="">선택하세요</option>' + 
                times.map(t => `<option value="${t}">${t}</option>`).join('');

            const methodSelect = document.getElementById('paymentMethod');
            methodSelect.innerHTML = '<option value="">선택하세요</option>' + 
                methods.map(m => `<option value="${m}">${m}</option>`).join('');

            // 배송날짜 기본값을 내일로 설정
            const tomorrow = new Date();
            tomorrow.setDate(tomorrow.getDate() + 1);
            document.getElementById('deliveryDate').valueAsDate = tomorrow;
            
            // 주문현황 날짜 기본값 설정
            const today = new Date();
            document.getElementById('statusStartDate').valueAsDate = today;
            document.getElementById('statusEndDate').valueAsDate = today;
        }

        // 빠른 검색
        function quickSearchCustomer(query) {
            if (!query || query.length < 4) {
                if (query.length > 0 && query.length < 4) {
                    alert('최소 4자리 이상 입력하세요');
                }
                return;
            }
            
            const customers = generateCustomers();
            const cleanQuery = query.replace(/-/g, '');
            
            const matches = customers.filter(c => {
                const cleanPhone = c.phone.replace(/-/g, '');
                return cleanPhone.includes(cleanQuery) || cleanPhone.endsWith(cleanQuery);
            });
            
            if (matches.length === 0) {
                alert('고객 정보를 찾을 수 없습니다');
            } else if (matches.length === 1) {
                showCustomerDetailModal(matches[0].phone);
            } else {
                // 여러 결과 - 선택 모달 표시
                const html = `
                    <div class="p-6">
                        <div class="flex justify-between items-center mb-4">
                            <h3 class="text-xl font-bold">검색 결과 (${matches.length}명)</h3>
                            <button onclick="closeModal()" class="text-2xl text-gray-500">&times;</button>
                        </div>
                        ${matches.map(customer => `
                            <div class="border-b py-3 cursor-pointer hover:bg-gray-50" 
                                onclick="showCustomerDetailModal('${customer.phone}')">
                                <div class="font-bold">${customer.name}</div>
                                <div class="text-sm text-gray-600">${customer.phone}</div>
                                <div class="text-sm text-orange-600">주문 ${customer.orderCount}회 · ${customer.totalAmount.toLocaleString()}원</div>
                            </div>
                        `).join('')}
                    </div>
                `;
                document.getElementById('modalBody').innerHTML = html;
                document.getElementById('modal').classList.add('show');
            }
        }

        // 탭 전환
        function switchTab(tab) {
            document.querySelectorAll('.tab-content').forEach(t => t.classList.remove('active'));
            document.querySelectorAll('.nav-tab').forEach(t => t.classList.remove('active'));
            
            document.getElementById('tab-' + tab).classList.add('active');
            event.target.classList.add('active');

            if (tab === 'order') {
                updateCurrentTimestamp();
                setInterval(updateCurrentTimestamp, 1000);
            }
            if (tab === 'customers') renderCustomers();
            if (tab === 'delivery') renderDeliveries();
            if (tab === 'status') loadOrderStatus();
            if (tab === 'message') renderMessageTab();
            if (tab === 'stats') renderStats();
            if (tab === 'settings') renderSettings();
        }

        // 고객 검색
        function searchCustomer(phone) {
            const customers = generateCustomers();
            const customer = customers.find(c => c.phone === phone);
            const infoDiv = document.getElementById('customerInfo');

            if (phone.length > 0 && customer) {
                infoDiv.innerHTML = `
                    <div class="bg-blue-50 border-2 border-blue-300 rounded-lg p-3">
                        <div class="flex justify-between items-center">
                            <div>
                                <span class="text-blue-700 font-bold">기존 고객: ${customer.name}님</span>
                                <span class="text-sm text-gray-600">(주문 ${customer.orderCount}회)</span>
                            </div>
                            <button onclick="fillCustomerInfo('${phone}')" 
                                class="px-4 py-2 bg-blue-500 text-white rounded-lg font-semibold text-sm">
                                정보 불러오기
                            </button>
                        </div>
                        <button onclick="showCustomerDetailModal('${phone}')" 
                            class="mt-2 text-sm text-blue-600 underline">
                            이전 주문 보기
                        </button>
                    </div>
                `;
            } else if (phone.length > 0) {
                infoDiv.innerHTML = `
                    <div class="bg-green-50 border-2 border-green-300 rounded-lg p-3">
                        <span class="text-green-700 font-bold">✨ 신규 고객입니다</span>
                    </div>
                `;
            } else {
                infoDiv.innerHTML = '';
            }
        }

        // 고객 정보 채우기
        function fillCustomerInfo(phone) {
            const customers = generateCustomers();
            const customer = customers.find(c => c.phone === phone);
            if (customer) {
                document.getElementById('ordererName').value = customer.name;
                document.getElementById('ordererAddress').value = customer.lastAddress || '';
                
                // 주문자와 동일 체크박스가 체크되어 있으면 받는 사람 정보도 동기화
                if (document.getElementById('sameAsOrderer').checked) {
                    syncIfSameAsOrderer();
                }
            }
        }
        
        // SMS 열기
        function openSMS(phone, message = '') {
            const iOS = /iPad|iPhone|iPod/.test(navigator.userAgent) && !window.MSStream;
            const separator = iOS ? '&' : '?';
            const smsUrl = `sms:${phone}${message ? `${separator}body=${encodeURIComponent(message)}` : ''}`;
            window.location.href = smsUrl;
        }
        
        // 카카오톡 열기
        function openKakao(phone) {
            copyToClipboard(phone);
            alert('전화번호가 복사되었습니다.\n카카오톡 앱에서 해당 번호를 검색해주세요.');
            
            try {
                window.location.href = 'kakaotalk://';
            } catch (e) {
                console.log('카카오톡 앱 열기 실패');
            }
        }
        
        // 클립보드 복사
        function copyToClipboard(text) {
            if (navigator.clipboard && navigator.clipboard.writeText) {
                navigator.clipboard.writeText(text);
            } else {
                const textarea = document.createElement('textarea');
                textarea.value = text;
                textarea.style.position = 'fixed';
                textarea.style.opacity = '0';
                document.body.appendChild(textarea);
                textarea.select();
                document.execCommand('copy');
                document.body.removeChild(textarea);
            }
        }

        // 고객 상세 정보 모달 표시
        function showCustomerDetailModal(phone) {
            const customers = generateCustomers();
            const customer = customers.find(c => c.phone === phone);
            
            if (!customer) {
                alert('고객 정보를 찾을 수 없습니다.');
                return;
            }

            const orders = getOrders()
                .filter(o => (o.ordererPhone || o.phone) === phone)
                .sort((a, b) => new Date(b.orderDate || b.timestamp) - new Date(a.orderDate || a.timestamp));

            const modalContent = `
                <div class="p-6">
                    <!-- 상단 섹션: 고객 기본 정보 -->
                    <div class="customer-info-section">
                        <div class="flex justify-between items-start mb-4">
                            <h2 class="text-2xl font-bold text-gray-900">${customer.name}</h2>
                            <button onclick="closeModal()" class="text-3xl text-gray-400 hover:text-gray-600 leading-none">&times;</button>
                        </div>
                        
                        <div class="space-y-3">
                            <div class="flex items-center gap-2">
                                <span class="text-xl">📞</span>
                                <a href="tel:${customer.phone}" class="text-blue-600 font-semibold text-lg hover:underline">
                                    ${customer.phone}
                                </a>
                            </div>
                            
                            <div class="flex gap-2">
                                <button onclick="openSMS('${customer.phone}')" class="action-button btn-sms flex-1">
                                    📱 문자 보내기
                                </button>
                                <button onclick="openKakao('${customer.phone}')" class="action-button btn-kakao flex-1">
                                    💬 카톡 보내기
                                </button>
                            </div>
                            
                            <div>
                                <div class="text-sm text-gray-600">최근 주문자 주소</div>
                                <div class="text-gray-900">${customer.lastAddress || '-'}</div>
                            </div>
                            
                            <div>
                                <div class="text-sm text-gray-600">최근 배송 주소</div>
                                <div class="text-gray-900">${customer.lastDeliveryAddress || '-'}</div>
                            </div>
                            
                            <div class="grid grid-cols-2 gap-4 pt-2">
                                <div>
                                    <div class="text-sm text-gray-600">첫 주문일</div>
                                    <div class="text-gray-900 font-semibold">
                                        ${new Date(customer.firstOrderDate).toLocaleDateString('ko-KR')}
                                    </div>
                                </div>
                                <div>
                                    <div class="text-sm text-gray-600">최근 주문일</div>
                                    <div class="text-gray-900 font-semibold">
                                        ${new Date(customer.lastOrderDate).toLocaleDateString('ko-KR')}
                                    </div>
                                </div>
                            </div>
                            
                            <div class="flex gap-4 pt-2">
                                <div class="flex-1 bg-orange-50 rounded-lg p-3 text-center">
                                    <div class="text-sm text-gray-600 mb-1">총 주문</div>
                                    <div class="text-2xl font-bold text-orange-600">${customer.orderCount}회</div>
                                </div>
                                <div class="flex-1 bg-orange-50 rounded-lg p-3 text-center">
                                    <div class="text-sm text-gray-600 mb-1">누적 금액</div>
                                    <div class="text-2xl font-bold text-orange-600">
                                        ${customer.totalAmount.toLocaleString()}원
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                    
                    <!-- 하단 섹션: 주문 이력 -->
                    <div>
                        <h3 class="text-lg font-bold text-gray-800 mb-3">📋 주문 이력</h3>
                        
                        ${orders.length > 0 ? orders.map(order => `
                            <div class="order-history-card">
                                <div class="order-history-card-header">
                                    📅 주문 접수: ${formatDateTimeKorean(order.orderDate || order.timestamp)}
                                </div>
                                <div class="order-history-card-body">
                                    <div class="order-menu-amount">
                                        <div class="order-menu">🍡 ${order.menu}</div>
                                        <div class="order-amount">${order.amount.toLocaleString()}원</div>
                                    </div>
                                    
                                    <div class="order-info-line">
                                        📦 배송: ${order.deliveryDate} ${order.deliveryTime}
                                    </div>
                                    <div class="order-info-line">
                                        👤 주문자: ${order.ordererName || order.name} (${order.ordererPhone || order.phone})
                                    </div>
                                    <div class="order-info-line">
                                        📍 받는 사람: ${order.receiverName || order.name} (${order.receiverPhone || order.phone})
                                    </div>
                                    <div class="order-info-line">
                                        🏠 배송지: ${order.receiverAddress || order.deliveryAddress}
                                    </div>
                                    
                                    <div class="order-badges">
                                        <span class="badge ${order.paymentStatus === '완료' ? 'badge-success' : 'badge-danger'}">
                                            ${order.paymentStatus}
                                        </span>
                                        <span class="badge badge-payment">
                                            ${order.paymentMethod}
                                        </span>
                                    </div>
                                    
                                    ${order.memo ? `
                                        <div class="order-memo">
                                            💬 ${order.memo}
                                        </div>
                                    ` : ''}
                                </div>
                            </div>
                        `).join('') : `
                            <div class="text-center text-gray-500 py-8">
                                <div class="text-4xl mb-2">🛒</div>
                                <div>아직 주문 이력이 없습니다</div>
                            </div>
                        `}
                    </div>
                    
                    <!-- 닫기 버튼 -->
                    <button onclick="closeModal()" 
                        class="w-full mt-4 py-4 bg-gray-600 text-white text-lg font-bold rounded-lg hover:bg-gray-700 transition-colors">
                        닫기
                    </button>
                </div>
            `;

            document.getElementById('modalBody').innerHTML = modalContent;
            document.getElementById('modal').classList.add('show');
        }

        // 이전 배송지 불러오기
        function loadPreviousAddresses() {
            const phone = document.getElementById('ordererPhone').value;
            if (!phone) {
                alert('전화번호를 먼저 입력하세요');
                return;
            }

            const customers = generateCustomers();
            const customer = customers.find(c => c.phone === phone);
            
            if (customer && customer.receiverAddresses && customer.receiverAddresses.length > 0) {
                const html = `
                    <div class="p-6">
                        <div class="flex justify-between items-center mb-4">
                            <h3 class="text-xl font-bold">이전 배송지</h3>
                            <button onclick="closeModal()" class="text-2xl text-gray-500">&times;</button>
                        </div>
                        ${customer.receiverAddresses.map(addr => `
                            <div class="border-b py-3 cursor-pointer hover:bg-gray-50" 
                                onclick="document.getElementById('receiverAddress').value='${addr}'; closeModal();">
                                📍 ${addr}
                            </div>
                        `).join('')}
                    </div>
                `;
                document.getElementById('modalBody').innerHTML = html;
                document.getElementById('modal').classList.add('show');
            } else {
                alert('저장된 배송지가 없습니다');
            }
        }

        // 결제 토글
        function togglePayment() {
            const toggle = document.getElementById('paymentToggle');
            const label = document.getElementById('paymentLabel');
            toggle.classList.toggle('active');
            
            if (toggle.classList.contains('active')) {
                label.textContent = '완료';
                label.className = 'text-lg font-semibold text-green-600';
            } else {
                label.textContent = '미완료';
                label.className = 'text-lg font-semibold text-red-600';
            }
        }

        // 주문 저장
        function saveOrder() {
            const ordererPhone = document.getElementById('ordererPhone').value;
            const ordererName = document.getElementById('ordererName').value;
            const ordererAddress = document.getElementById('ordererAddress').value;
            const receiverName = document.getElementById('receiverName').value;
            const receiverPhone = document.getElementById('receiverPhone').value;
            const receiverAddress = document.getElementById('receiverAddress').value;
            const sourceSelect = document.getElementById('source').value;
            const customSource = document.getElementById('customSource').value;
            const menuSelect = document.getElementById('menu').value;
            const customMenu = document.getElementById('customMenu').value;
            const amount = document.getElementById('amount').value;
            const deliveryDate = document.getElementById('deliveryDate').value;
            const deliveryTime = document.getElementById('deliveryTime').value;

            // 유입경로 처리
            let finalSource = sourceSelect;
            if (sourceSelect === '직접입력') {
                if (!customSource) {
                    alert('유입경로를 직접 입력하세요');
                    return;
                }
                finalSource = customSource;
                // 새 경로를 sources에 추가 (중복 체크)
                const sources = getSources();
                if (!sources.includes(customSource)) {
                    sources.splice(sources.length - 1, 0, customSource); // '직접입력' 앞에 추가
                    localStorage.setItem('sources', JSON.stringify(sources));
                }
            }

            // 메뉴 처리
            let finalMenu = menuSelect;
            if (menuSelect === '직접입력') {
                if (!customMenu) {
                    alert('메뉴를 직접 입력하세요');
                    return;
                }
                finalMenu = customMenu;
            }

            // 필수 입력 체크
            if (!ordererPhone || !ordererName || !receiverName || !receiverPhone || !receiverAddress || !finalSource || !finalMenu || !amount || !deliveryDate || !deliveryTime) {
                alert('필수 항목을 모두 입력하세요');
                return;
            }

            const now = new Date();
            const order = {
                id: Date.now(),
                timestamp: now.toISOString(),
                orderDate: now.toISOString(),
                // 주문자 정보
                ordererPhone,
                ordererName,
                ordererAddress,
                // 받는 사람 정보
                receiverName,
                receiverPhone,
                receiverAddress,
                // 기존 호환성을 위한 필드
                phone: ordererPhone,
                name: ordererName,
                address: ordererAddress,
                deliveryAddress: receiverAddress,
                // 주문 정보
                source: finalSource,
                menu: finalMenu,
                amount: parseInt(amount),
                deliveryDate,
                deliveryTime,
                paymentStatus: document.getElementById('paymentToggle').classList.contains('active') ? '완료' : '미완료',
                paymentMethod: document.getElementById('paymentMethod').value,
                memo: document.getElementById('memo').value
            };

            const orders = getOrders();
            orders.push(order);
            localStorage.setItem('orders', JSON.stringify(orders));

            alert('✅ 주문이 저장되었습니다!');
            
            // 폼 초기화
            document.getElementById('ordererPhone').value = '';
            document.getElementById('ordererName').value = '';
            document.getElementById('ordererAddress').value = '';
            document.getElementById('receiverName').value = '';
            document.getElementById('receiverPhone').value = '';
            document.getElementById('receiverAddress').value = '';
            document.getElementById('amount').value = '';
            document.getElementById('memo').value = '';
            document.getElementById('customerInfo').innerHTML = '';
            document.getElementById('customSource').style.display = 'none';
            document.getElementById('customSource').value = '';
            document.getElementById('customMenu').style.display = 'none';
            document.getElementById('customMenu').value = '';
            document.getElementById('quickSearch').value = '';
            
            // 체크박스 초기화
            const checkbox = document.getElementById('sameAsOrderer');
            if (checkbox.checked) {
                checkbox.checked = false;
                document.getElementById('receiverName').disabled = false;
                document.getElementById('receiverPhone').disabled = false;
                document.getElementById('receiverAddress').disabled = false;
                document.getElementById('receiverName').classList.remove('disabled-input');
                document.getElementById('receiverPhone').classList.remove('disabled-input');
                document.getElementById('receiverAddress').classList.remove('disabled-input');
            }
            
            populateSelects();
            updateCurrentTimestamp();
        }

        // 고객 목록 렌더링
        function renderCustomers() {
            const customers = generateCustomers().sort((a, b) => b.orderCount - a.orderCount);
            const html = customers.map(customer => {
                const region = customer.lastDeliveryAddress ? customer.lastDeliveryAddress.split(' ')[0] : '';
                return `
                    <div class="customer-card bg-white rounded-xl shadow-lg p-4 mb-3">
                        <div class="flex justify-between items-start mb-3">
                            <div class="flex-1">
                                <div class="text-lg font-bold text-gray-800">${customer.name}</div>
                                <div class="text-sm text-gray-600">${customer.phone}</div>
                                <div class="text-xs text-gray-500 mt-1">
                                    📦 주문 ${customer.orderCount}회 | ${region || '주소 없음'}
                                </div>
                            </div>
                            <div class="text-right">
                                <div class="text-sm font-semibold text-orange-600">${customer.totalAmount.toLocaleString()}원</div>
                            </div>
                        </div>
                        <div class="grid grid-cols-3 gap-2">
                            <button onclick="openSMS('${customer.phone}')" class="action-button btn-sms text-sm">
                                📱 문자
                            </button>
                            <button onclick="openKakao('${customer.phone}')" class="action-button btn-kakao text-sm">
                                💬 카톡
                            </button>
                            <button onclick="showCustomerDetailModal('${customer.phone}')" class="action-button btn-detail text-sm">
                                👁 상세보기
                            </button>
                        </div>
                    </div>
                `;
            }).join('');
            document.getElementById('customerList').innerHTML = html;
        }

        function filterCustomers(query) {
            const customers = generateCustomers();
            const filtered = customers.filter(c => 
                c.name.includes(query) || c.phone.includes(query)
            ).sort((a, b) => b.orderCount - a.orderCount);
            
            const html = filtered.map(customer => {
                const region = customer.lastDeliveryAddress ? customer.lastDeliveryAddress.split(' ')[0] : '';
                return `
                    <div class="customer-card bg-white rounded-xl shadow-lg p-4 mb-3">
                        <div class="flex justify-between items-start mb-3">
                            <div class="flex-1">
                                <div class="text-lg font-bold text-gray-800">${customer.name}</div>
                                <div class="text-sm text-gray-600">${customer.phone}</div>
                                <div class="text-xs text-gray-500 mt-1">
                                    📦 주문 ${customer.orderCount}회 | ${region || '주소 없음'}
                                </div>
                            </div>
                            <div class="text-right">
                                <div class="text-sm font-semibold text-orange-600">${customer.totalAmount.toLocaleString()}원</div>
                            </div>
                        </div>
                        <div class="grid grid-cols-3 gap-2">
                            <button onclick="openSMS('${customer.phone}')" class="action-button btn-sms text-sm">
                                📱 문자
                            </button>
                            <button onclick="openKakao('${customer.phone}')" class="action-button btn-kakao text-sm">
                                💬 카톡
                            </button>
                            <button onclick="showCustomerDetailModal('${customer.phone}')" class="action-button btn-detail text-sm">
                                👁 상세보기
                            </button>
                        </div>
                    </div>
                `;
            }).join('') || '<div class="text-center text-gray-500 py-8">검색 결과가 없습니다</div>';
            document.getElementById('customerList').innerHTML = html;
        }

        // 오늘 배송 렌더링
        function renderDeliveries() {
            const today = new Date().toISOString().split('T')[0];
            document.getElementById('todayDate').textContent = new Date().toLocaleDateString('ko-KR', {
                year: 'numeric',
                month: 'long',
                day: 'numeric'
            });

            let orders = getOrders().filter(o => o.deliveryDate === today);
            
            // 시간순 정렬
            orders.sort((a, b) => {
                const timeA = parseInt(a.deliveryTime);
                const timeB = parseInt(b.deliveryTime);
                return timeA - timeB;
            });

            const hideCompleted = document.getElementById('hideCompleted').checked;
            const completedOrders = JSON.parse(localStorage.getItem('completedOrders') || '{}');

            if (hideCompleted) {
                orders = orders.filter(o => !completedOrders[o.id]);
            }

            const html = orders.length > 0 ? orders.map(order => `
                <div class="order-history-card ${completedOrders[order.id] ? 'completed' : ''} ${order.paymentStatus === '미완료' ? 'unpaid' : ''}">
                    <div class="order-history-card-header">
                        <div class="flex justify-between items-center">
                            <span>📅 주문: ${formatDateTimeKorean(order.orderDate || order.timestamp)}</span>
                            <label class="flex items-center gap-2">
                                <input type="checkbox" ${completedOrders[order.id] ? 'checked' : ''} 
                                    onchange="toggleDeliveryComplete(${order.id})" class="w-5 h-5">
                                <span class="text-sm font-semibold">완료</span>
                            </label>
                        </div>
                    </div>
                    <div class="order-history-card-body">
                        <div class="order-menu-amount">
                            <div>
                                <div class="order-menu">🍡 ${order.menu}</div>
                                <div class="text-lg font-bold mt-1">${order.receiverName || order.name}</div>
                                <a href="tel:${order.receiverPhone || order.phone}" class="text-blue-600 text-sm">${order.receiverPhone || order.phone}</a>
                            </div>
                            <div class="order-amount">${order.amount.toLocaleString()}원</div>
                        </div>
                        
                        <div class="order-info-line" style="font-size: 16px; font-weight: 600; color: #F97316; margin-top: 8px;">
                            🚚 배송: ${order.deliveryDate} ${order.deliveryTime}
                        </div>
                        <div class="order-info-line">
                            📍 ${order.receiverAddress || order.deliveryAddress}
                        </div>
                        ${(order.ordererName !== order.receiverName || order.ordererPhone !== order.receiverPhone) ? `
                        <div class="order-info-line" style="color: #6366f1;">
                            👤 주문자: ${order.ordererName || order.name} (${order.ordererPhone || order.phone})
                        </div>
                        ` : ''}
                        
                        <div class="order-badges">
                            <span class="badge ${order.paymentStatus === '완료' ? 'badge-success' : 'badge-danger'}">
                                ${order.paymentStatus}
                            </span>
                            <span class="badge badge-payment">
                                ${order.paymentMethod}
                            </span>
                        </div>
                        
                        ${order.memo ? `
                            <div class="order-memo">
                                💬 ${order.memo}
                            </div>
                        ` : ''}
                    </div>
                </div>
            `).join('') : '<div class="text-center text-gray-500 py-8">오늘 배송 예정이 없습니다</div>';

            document.getElementById('deliveryList').innerHTML = html;
        }

        function toggleDeliveryComplete(orderId) {
            const completedOrders = JSON.parse(localStorage.getItem('completedOrders') || '{}');
            if (completedOrders[orderId]) {
                delete completedOrders[orderId];
            } else {
                completedOrders[orderId] = true;
            }
            localStorage.setItem('completedOrders', JSON.stringify(completedOrders));
            renderDeliveries();
        }

        // 주문현황 조회
        function loadOrderStatus() {
            const startDate = document.getElementById('statusStartDate').value;
            const endDate = document.getElementById('statusEndDate').value;
            
            if (!startDate || !endDate) {
                alert('날짜를 선택하세요');
                return;
            }
            
            const orders = getOrders();
            const startTime = new Date(startDate + 'T00:00:00').getTime();
            const endTime = new Date(endDate + 'T23:59:59').getTime();
            
            currentStatusOrders = orders.filter(o => {
                const orderTime = new Date(o.orderDate || o.timestamp).getTime();
                return orderTime >= startTime && orderTime <= endTime;
            }).sort((a, b) => new Date(b.orderDate || b.timestamp) - new Date(a.orderDate || a.timestamp));
            
            renderOrderStatusTable(currentStatusOrders, startDate, endDate);
        }

        function loadAllOrderStatus() {
            currentStatusOrders = getOrders().sort((a, b) => 
                new Date(b.orderDate || b.timestamp) - new Date(a.orderDate || a.timestamp)
            );
            renderOrderStatusTable(currentStatusOrders, '', '');
        }

        function renderOrderStatusTable(orders, startDate, endDate) {
            // 인쇄 제목 업데이트
            const printTitle = document.getElementById('printTitle');
            if (startDate && endDate) {
                printTitle.textContent = `주문현황 (${startDate} ~ ${endDate})`;
            } else {
                printTitle.textContent = '주문현황 (전체)';
            }
            
            // 요약 정보
            const totalOrders = orders.length;
            const totalAmount = orders.reduce((sum, o) => sum + o.amount, 0);
            const avgAmount = totalOrders > 0 ? Math.round(totalAmount / totalOrders) : 0;
            const paidCount = orders.filter(o => o.paymentStatus === '완료').length;
            const unpaidCount = orders.filter(o => o.paymentStatus === '미완료').length;
            
            document.getElementById('statusSummary').innerHTML = `
                <div class="stat-card rounded-xl shadow-lg p-3">
                    <div class="text-xs text-gray-600 mb-1">총 주문</div>
                    <div class="text-xl font-bold text-orange-600">${totalOrders}건</div>
                </div>
                <div class="stat-card rounded-xl shadow-lg p-3">
                    <div class="text-xs text-gray-600 mb-1">총 매출</div>
                    <div class="text-xl font-bold text-orange-600">${totalAmount.toLocaleString()}원</div>
                </div>
                <div class="stat-card rounded-xl shadow-lg p-3">
                    <div class="text-xs text-gray-600 mb-1">평균 금액</div>
                    <div class="text-xl font-bold text-blue-600">${avgAmount.toLocaleString()}원</div>
                </div>
                <div class="stat-card rounded-xl shadow-lg p-3">
                    <div class="text-xs text-gray-600 mb-1">완료/미완료</div>
                    <div class="text-xl font-bold">
                        <span class="text-green-600">${paidCount}</span> / 
                        <span class="text-red-600">${unpaidCount}</span>
                    </div>
                </div>
            `;
            
            // 테이블
            const tableHtml = orders.length > 0 ? `
                <table class="w-full">
                    <thead>
                        <tr>
                            <th style="min-width:50px;">번호</th>
                            <th style="min-width:140px;">주문일시</th>
                            <th style="min-width:80px;">주문자</th>
                            <th style="min-width:80px;">받는사람</th>
                            <th style="min-width:110px;">받는사람연락처</th>
                            <th style="min-width:100px;">주문내용</th>
                            <th style="min-width:90px;">금액</th>
                            <th style="min-width:100px;">배송날짜</th>
                            <th style="min-width:70px;">시간</th>
                            <th style="min-width:80px;">결제</th>
                            <th style="min-width:90px;">결제수단</th>
                        </tr>
                    </thead>
                    <tbody>
                        ${orders.map((order, index) => `
                            <tr onclick="showCustomerDetailModal('${order.ordererPhone || order.phone}')">
                                <td style="text-align:center;">${index + 1}</td>
                                <td style="font-size:12px;">${formatDateTimeKorean(order.orderDate || order.timestamp).replace(' 오전 ', ' ').replace(' 오후 ', ' ')}</td>
                                <td>${order.ordererName || order.name}</td>
                                <td>${order.receiverName || order.name}</td>
                                <td style="font-size:13px;">${order.receiverPhone || order.phone}</td>
                                <td>${order.menu}</td>
                                <td style="text-align:right; font-weight:600;">${order.amount.toLocaleString()}원</td>
                                <td>${order.deliveryDate}</td>
                                <td style="text-align:center;">${order.deliveryTime}</td>
                                <td style="text-align:center;">
                                    <span class="badge ${order.paymentStatus === '완료' ? 'badge-success' : 'badge-danger'}" style="font-size:11px; padding:4px 8px;">
                                        ${order.paymentStatus}
                                    </span>
                                </td>
                                <td style="text-align:center;">${order.paymentMethod}</td>
                            </tr>
                        `).join('')}
                    </tbody>
                </table>
            ` : '<div class="text-center text-gray-500 py-8">조회된 주문이 없습니다</div>';
            
            document.getElementById('statusTableContainer').innerHTML = `
                <div class="order-status-table">
                    ${tableHtml}
                </div>
            `;
        }

        function printOrderStatus() {
            if (currentStatusOrders.length === 0) {
                alert('조회된 주문이 없습니다');
                return;
            }
            
            try {
                window.print();
            } catch (error) {
                console.error('인쇄 오류:', error);
                alert('인쇄 중 오류가 발생했습니다. 다시 시도해주세요.');
            }
        }

        function exportOrderStatusCSV() {
            if (currentStatusOrders.length === 0) {
                alert('조회된 주문이 없습니다');
                return;
            }
            
            try {
                const startDate = document.getElementById('statusStartDate').value || 'all';
                const endDate = document.getElementById('statusEndDate').value || 'all';
                
                // UTF-8 BOM 추가
                const BOM = '\uFEFF';
                
                // CSV 헤더
                const headers = ['번호', '주문일시', '주문자', '주문자연락처', '받는사람', '받는사람연락처', '배송주소', '주문내용', '주문금액', '배송날짜', '배송시간', '결제여부', '결제수단', '유입경로'];
                
                // CSV 데이터 생성
                let csvContent = BOM + headers.join(',') + '\n';
                
                currentStatusOrders.forEach((order, index) => {
                    const row = [
                        index + 1,
                        formatDateTimeKorean(order.orderDate || order.timestamp),
                        order.ordererName || order.name || '',
                        order.ordererPhone || order.phone || '',
                        order.receiverName || order.name || '',
                        order.receiverPhone || order.phone || '',
                        order.receiverAddress || order.deliveryAddress || '',
                        order.menu || '',
                        order.amount || 0,
                        order.deliveryDate || '',
                        order.deliveryTime || '',
                        order.paymentStatus || '',
                        order.paymentMethod || '',
                        order.source || ''
                    ];
                    
                    // CSV 이스케이프 처리
                    const escapedRow = row.map(cell => {
                        const cellStr = String(cell);
                        if (cellStr.includes(',') || cellStr.includes('"') || cellStr.includes('\n')) {
                            return '"' + cellStr.replace(/"/g, '""') + '"';
                        }
                        return cellStr;
                    });
                    
                    csvContent += escapedRow.join(',') + '\n';
                });
                
                // Blob 생성
                const blob = new Blob([csvContent], { type: 'text/csv;charset=utf-8;' });
                
                // 다운로드 링크 생성
                const link = document.createElement('a');
                const url = URL.createObjectURL(blob);
                
                const fileName = `주문현황_${startDate.replace(/-/g, '')}_${endDate.replace(/-/g, '')}.csv`;
                
                link.setAttribute('href', url);
                link.setAttribute('download', fileName);
                link.style.visibility = 'hidden';
                
                document.body.appendChild(link);
                link.click();
                document.body.removeChild(link);
                
                // URL 해제
                setTimeout(() => URL.revokeObjectURL(url), 100);
                
                alert('✅ CSV 파일이 다운로드되었습니다.');
            } catch (error) {
                console.error('CSV 다운로드 오류:', error);
                alert('CSV 다운로드 중 오류가 발생했습니다. 다시 시도해주세요.');
            }
        }
        
        // 문자 발송 탭 렌더링
        function renderMessageTab() {
            applyMessageFilters();
        }
        
        // 필터 변경 처리
        function handleFilterChange() {
            const allChecked = document.getElementById('filterAll').checked;
            
            document.getElementById('filterSource').disabled = allChecked;
            document.getElementById('filterAddress').disabled = allChecked;
            document.getElementById('filterStartDate').disabled = allChecked;
            document.getElementById('filterEndDate').disabled = allChecked;
            document.getElementById('filterVIP').disabled = allChecked;
        }
        
        // 메시지 필터 적용
        function applyMessageFilters() {
            let customers = generateCustomers();
            
            const allChecked = document.getElementById('filterAll').checked;
            
            if (!allChecked) {
                const source = document.getElementById('filterSource').value;
                const address = document.getElementById('filterAddress').value;
                const startDate = document.getElementById('filterStartDate').value;
                const endDate = document.getElementById('filterEndDate').value;
                const vipOnly = document.getElementById('filterVIP').checked;
                
                const orders = getOrders();
                
                // 유입경로 필터
                if (source) {
                    const filteredPhones = new Set(orders.filter(o => o.source === source).map(o => o.ordererPhone || o.phone));
                    customers = customers.filter(c => filteredPhones.has(c.phone));
                }
                
                // 주소 검색
                if (address) {
                    customers = customers.filter(c => 
                        c.addresses.some(addr => addr.includes(address)) ||
                        (c.lastAddress && c.lastAddress.includes(address)) ||
                        (c.lastDeliveryAddress && c.lastDeliveryAddress.includes(address))
                    );
                }
                
                // 기간 필터
                if (startDate && endDate) {
                    const startTime = new Date(startDate + 'T00:00:00').getTime();
                    const endTime = new Date(endDate + 'T23:59:59').getTime();
                    
                    const filteredPhones = new Set(
                        orders.filter(o => {
                            const orderTime = new Date(o.orderDate || o.timestamp).getTime();
                            return orderTime >= startTime && orderTime <= endTime;
                        }).map(o => o.ordererPhone || o.phone)
                    );
                    customers = customers.filter(c => filteredPhones.has(c.phone));
                }
                
                // VIP 필터
                if (vipOnly) {
                    customers = customers.filter(c => c.orderCount >= 3);
                }
            }
            
            filteredCustomers = customers;
            selectedCustomers.clear();
            renderMessageCustomerList();
        }
        
        // 메시지 필터 초기화
        function resetMessageFilters() {
            document.getElementById('filterAll').checked = false;
            document.getElementById('filterSource').value = '';
            document.getElementById('filterAddress').value = '';
            document.getElementById('filterStartDate').value = '';
            document.getElementById('filterEndDate').value = '';
            document.getElementById('filterVIP').checked = false;
            handleFilterChange();
            applyMessageFilters();
        }
        
        // 메시지 고객 목록 렌더링
        function renderMessageCustomerList() {
            const html = filteredCustomers.map(customer => {
                const region = customer.lastDeliveryAddress ? customer.lastDeliveryAddress.split(' ')[0] : '';
                const isSelected = selectedCustomers.has(customer.phone);
                
                return `
                    <div class="customer-select-card ${isSelected ? 'selected' : ''}" 
                        onclick="toggleCustomerSelection('${customer.phone}')">
                        <div class="flex items-start gap-3">
                            <input type="checkbox" ${isSelected ? 'checked' : ''} 
                                onclick="event.stopPropagation(); toggleCustomerSelection('${customer.phone}')" 
                                class="w-5 h-5 mt-1">
                            <div class="flex-1">
                                <div class="font-bold text-gray-800">${customer.name} (${customer.phone})</div>
                                <div class="text-sm text-gray-600">주문 ${customer.orderCount}회 | ${region || '주소 없음'}</div>
                                <div class="flex gap-2 mt-2">
                                    <button onclick="event.stopPropagation(); openSMS('${customer.phone}')" 
                                        class="action-button btn-sms text-xs px-3 py-1">
                                        📱 문자
                                    </button>
                                    <button onclick="event.stopPropagation(); openKakao('${customer.phone}')" 
                                        class="action-button btn-kakao text-xs px-3 py-1">
                                        💬 카톡
                                    </button>
                                </div>
                            </div>
                        </div>
                    </div>
                `;
            }).join('');
            
            document.getElementById('messageCustomerList').innerHTML = html || 
                '<div class="text-center text-gray-500 py-4">필터 조건에 맞는 고객이 없습니다</div>';
            
            document.getElementById('selectedCount').textContent = selectedCustomers.size;
        }
        
        // 고객 선택 토글
        function toggleCustomerSelection(phone) {
            if (selectedCustomers.has(phone)) {
                selectedCustomers.delete(phone);
            } else {
                selectedCustomers.add(phone);
            }
            renderMessageCustomerList();
        }
        
        // 전체 선택
        function selectAllCustomers() {
            filteredCustomers.forEach(c => selectedCustomers.add(c.phone));
            renderMessageCustomerList();
        }
        
        // 전체 해제
        function deselectAllCustomers() {
            selectedCustomers.clear();
            renderMessageCustomerList();
        }
        
        // 템플릿 선택
        function selectTemplate(name) {
            const templates = getMessageTemplates();
            const message = templates[name] || '';
            document.getElementById('messagePreview').value = message;
            document.getElementById('messageLength').textContent = message.length;
        }
        
        // 새 템플릿 추가
        function addNewTemplate() {
            const name = prompt('템플릿 이름:');
            if (!name) return;
            
            const message = prompt('메시지 내용:');
            if (!message) return;
            
            const templates = getMessageTemplates();
            templates[name] = message;
            localStorage.setItem('messageTemplates', JSON.stringify(templates));
            
            alert('✅ 템플릿이 저장되었습니다!');
        }
        
        // 전화번호 복사
        function copyPhoneNumbers() {
            if (selectedCustomers.size === 0) {
                alert('고객을 선택하세요');
                return;
            }
            
            const format = document.querySelector('input[name="copyFormat"]:checked').value;
            const customers = generateCustomers().filter(c => selectedCustomers.has(c.phone));
            const phones = customers.map(c => c.phone);
            
            const text = format === 'comma' ? phones.join(',') : phones.join('\n');
            
            copyToClipboard(text);
            alert(`✅ ${phones.length}개 전화번호가 복사되었습니다`);
        }
        
        // 문자앱 열기
        function openSMSApp() {
            if (selectedCustomers.size === 0) {
                alert('고객을 선택하세요');
                return;
            }
            
            const customers = generateCustomers().filter(c => selectedCustomers.has(c.phone));
            const phone = customers[0].phone; // 첫 번째 고객
            const message = document.getElementById('messagePreview').value;
            
            openSMS(phone, message);
            
            if (customers.length > 1) {
                alert(`첫 번째 고객(${customers[0].name})과의 대화가 열립니다.\n나머지 고객에게는 전화번호를 복사하여 사용하세요.`);
            }
        }
        
        // 단체 카톡
        function openKakaoGroup() {
            if (selectedCustomers.size === 0) {
                alert('고객을 선택하세요');
                return;
            }
            
            copyPhoneNumbers();
            alert('전화번호가 복사되었습니다.\n카카오톡 앱에서 그룹을 만들고 복사한 번호로 초대해주세요.');
            
            try {
                window.location.href = 'kakaotalk://';
            } catch (e) {
                console.log('카카오톡 앱 열기 실패');
            }
        }

        // 통계 렌더링
        function renderStats() {
            const orders = getOrders();
            const now = new Date();
            const thisMonth = orders.filter(o => {
                const orderDate = new Date(o.orderDate || o.timestamp);
                return orderDate.getMonth() === now.getMonth() && 
                       orderDate.getFullYear() === now.getFullYear();
            });

            document.getElementById('statOrders').textContent = thisMonth.length;
            document.getElementById('statRevenue').textContent = 
                thisMonth.reduce((sum, o) => sum + o.amount, 0).toLocaleString() + '원';
            document.getElementById('statPaid').textContent = 
                thisMonth.filter(o => o.paymentStatus === '완료').length;
            document.getElementById('statUnpaid').textContent = 
                thisMonth.filter(o => o.paymentStatus === '미완료').length;

            // 인기 메뉴
            const menuCount = {};
            orders.forEach(o => {
                menuCount[o.menu] = (menuCount[o.menu] || 0) + 1;
            });
            const topMenus = Object.entries(menuCount)
                .sort((a, b) => b[1] - a[1])
                .slice(0, 5);
            const maxCount = topMenus[0]?.[1] || 1;
            
            document.getElementById('menuChart').innerHTML = topMenus.map(([menu, count]) => `
                <div class="bar-item">
                    <div class="w-24 text-sm font-semibold">${menu}</div>
                    <div class="flex-1">
                        <div class="bar" style="width: ${(count / maxCount) * 100}%"></div>
                    </div>
                    <div class="w-12 text-right text-sm font-bold">${count}회</div>
                </div>
            `).join('') || '<div class="text-gray-500 text-center py-4">데이터 없음</div>';

            // 유입경로
            const sourceCount = {};
            orders.forEach(o => {
                sourceCount[o.source] = (sourceCount[o.source] || 0) + 1;
            });
            const sortedSources = Object.entries(sourceCount).sort((a, b) => b[1] - a[1]);
            const totalOrders = orders.length || 1;
            
            document.getElementById('sourceChart').innerHTML = sortedSources.map(([source, count]) => `
                <div class="bar-item">
                    <div class="w-24 text-sm font-semibold">${source}</div>
                    <div class="flex-1">
                        <div class="bar" style="width: ${(count / totalOrders) * 100}%"></div>
                    </div>
                    <div class="w-16 text-right text-sm font-bold">${count}회 (${Math.round(count/totalOrders*100)}%)</div>
                </div>
            `).join('') || '<div class="text-gray-500 text-center py-4">데이터 없음</div>';
        }

        // 설정 렌더링
        function renderSettings() {
            const menus = getMenus();
            document.getElementById('menuList').innerHTML = menus.map((menu, i) => `
                <div class="flex justify-between items-center p-3 bg-orange-50 rounded-lg mb-2">
                    <span>${menu}</span>
                    <button onclick="deleteMenu(${i})" class="text-red-500 font-bold">삭제</button>
                </div>
            `).join('');

            const sources = getSources();
            document.getElementById('sourceList').innerHTML = sources.map((source, i) => `
                <div class="flex justify-between items-center p-3 bg-orange-50 rounded-lg mb-2">
                    <span>${source}</span>
                    ${source !== '직접입력' ? `<button onclick="deleteSource(${i})" class="text-red-500 font-bold">삭제</button>` : ''}
                </div>
            `).join('');
        }

        function addMenu() {
            const name = prompt('새 메뉴 이름:');
            if (name) {
                const menus = getMenus();
                menus.push(name);
                localStorage.setItem('menus', JSON.stringify(menus));
                populateSelects();
                renderSettings();
            }
        }

        function deleteMenu(index) {
            if (confirm('정말 삭제하시겠습니까?')) {
                const menus = getMenus();
                menus.splice(index, 1);
                localStorage.setItem('menus', JSON.stringify(menus));
                populateSelects();
                renderSettings();
            }
        }

        function addSource() {
            const name = prompt('새 유입경로 이름:');
            if (name) {
                const sources = getSources();
                sources.splice(sources.length - 1, 0, name); // '직접입력' 앞에 추가
                localStorage.setItem('sources', JSON.stringify(sources));
                populateSelects();
                renderSettings();
            }
        }

        function deleteSource(index) {
            const sources = getSources();
            if (sources[index] === '직접입력') {
                alert('직접입력은 삭제할 수 없습니다');
                return;
            }
            if (confirm('정말 삭제하시겠습니까?')) {
                sources.splice(index, 1);
                localStorage.setItem('sources', JSON.stringify(sources));
                populateSelects();
                renderSettings();
            }
        }

        function backupData() {
            const data = {
                orders: getOrders(),
                menus: getMenus(),
                sources: getSources(),
                deliveryTimes: getDeliveryTimes(),
                paymentMethods: getPaymentMethods(),
                messageTemplates: getMessageTemplates()
            };
            
            const blob = new Blob([JSON.stringify(data, null, 2)], { type: 'application/json' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `떡집관리_백업_${new Date().toISOString().split('T')[0]}.json`;
            a.click();
            URL.revokeObjectURL(url);
        }

        function restoreData(event) {
            const file = event.target.files[0];
            if (file) {
                const reader = new FileReader();
                reader.onload = function(e) {
                    try {
                        const data = JSON.parse(e.target.result);
                        if (confirm('데이터를 불러오면 현재 데이터와 병합됩니다. 계속하시겠습니까?')) {
                            if (data.orders) {
                                const existingOrders = getOrders();
                                localStorage.setItem('orders', JSON.stringify([...existingOrders, ...data.orders]));
                            }
                            if (data.menus) localStorage.setItem('menus', JSON.stringify(data.menus));
                            if (data.sources) localStorage.setItem('sources', JSON.stringify(data.sources));
                            if (data.deliveryTimes) localStorage.setItem('deliveryTimes', JSON.stringify(data.deliveryTimes));
                            if (data.paymentMethods) localStorage.setItem('paymentMethods', JSON.stringify(data.paymentMethods));
                            if (data.messageTemplates) localStorage.setItem('messageTemplates', JSON.stringify(data.messageTemplates));
                            alert('데이터를 성공적으로 불러왔습니다!');
                            location.reload();
                        }
                    } catch (err) {
                        alert('파일을 읽을 수 없습니다.');
                    }
                };
                reader.readAsText(file);
            }
        }

        function deleteAllData() {
            if (confirm('⚠️ 모든 데이터를 삭제하시겠습니까?')) {
                if (confirm('⚠️ 정말로 삭제하시겠습니까? 복구할 수 없습니다!')) {
                    localStorage.clear();
                    alert('모든 데이터가 삭제되었습니다.');
                    location.reload();
                }
            }
        }

        // 모달
        function closeModal(event) {
            if (!event || event.target.id === 'modal' || event.target.tagName === 'BUTTON') {
                document.getElementById('modal').classList.remove('show');
            }
        }

        // ESC 키로 모달 닫기
        document.addEventListener('keydown', function(e) {
            if (e.key === 'Escape') {
                closeModal();
            }
        });

        // 초기화
        initializeData();
        populateSelects();
        updateCurrentTimestamp();
        setInterval(updateCurrentTimestamp, 1000);
    </script>

    <!-- PWA 기능 추가 -->
    <script>
        // Web App Manifest 생성
        const manifestData = {
            "name": "떡집 고객관리 시스템",
            "short_name": "떡집관리",
            "description": "떡집 주문, 고객, 배송 관리",
            "start_url": "./",
            "display": "standalone",
            "background_color": "#ffffff",
            "theme_color": "#F97316",
            "orientation": "portrait-primary",
            "icons": [
                {
                    "src": "data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 192 192'><circle cx='96' cy='96' r='88' fill='%23ff9800'/><text y='135' x='96' text-anchor='middle' font-size='100'>🍡</text></svg>",
                    "sizes": "192x192",
                    "type": "image/svg+xml",
                    "purpose": "any maskable"
                },
                {
                    "src": "data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 512 512'><circle cx='256' cy='256' r='240' fill='%23ff9800'/><text y='360' x='256' text-anchor='middle' font-size='280'>🍡</text></svg>",
                    "sizes": "512x512",
                    "type": "image/svg+xml",
                    "purpose": "any maskable"
                }
            ]
        };

        const manifestBlob = new Blob([JSON.stringify(manifestData)], { type: 'application/json' });
        const manifestURL = URL.createObjectURL(manifestBlob);
        document.querySelector('link[rel="manifest"]').setAttribute('href', manifestURL);

        // Service Worker 등록
        if ('serviceWorker' in navigator) {
            window.addEventListener('load', () => {
                const swCode = `
                    const CACHE_NAME = 'ricecake-crm-v1';
                    
                    self.addEventListener('install', (event) => {
                        event.waitUntil(
                            caches.open(CACHE_NAME).then((cache) => {
                                return cache.addAll(['./', './index.html']);
                            })
                        );
                    });
                    
                    self.addEventListener('fetch', (event) => {
                        event.respondWith(
                            caches.match(event.request).then((response) => {
                                return response || fetch(event.request);
                            })
                        );
                    });
                    
                    self.addEventListener('activate', (event) => {
                        event.waitUntil(
                            caches.keys().then((cacheNames) => {
                                return Promise.all(
                                    cacheNames.map((cacheName) => {
                                        if (cacheName !== CACHE_NAME) {
                                            return caches.delete(cacheName);
                                        }
                                    })
                                );
                            })
                        );
                    });
                `;
                
                const swBlob = new Blob([swCode], { type: 'application/javascript' });
                const swURL = URL.createObjectURL(swBlob);
                
                navigator.serviceWorker.register(swURL)
                    .then(() => console.log('Service Worker registered'))
                    .catch((err) => console.log('Service Worker registration failed:', err));
            });
        }

        // PWA 설치 프롬프트
        let deferredPrompt;

        window.addEventListener('beforeinstallprompt', (e) => {
            e.preventDefault();
            deferredPrompt = e;
            
            // 3초 후 자동으로 설치 프롬프트 표시 (한 번만)
            setTimeout(() => {
                if (deferredPrompt && !localStorage.getItem('pwa-prompted')) {
                    deferredPrompt.prompt();
                    deferredPrompt.userChoice.then((choiceResult) => {
                        localStorage.setItem('pwa-prompted', 'true');
                        deferredPrompt = null;
                    });
                }
            }, 3000
                        });
        });

        // 앱 설치 완료 감지
        window.addEventListener('appinstalled', () => {
            console.log('PWA installed successfully');
        });

        // iOS 감지 및 홈 화면 추가 안내
        function isIOS() {
            return /iPhone|iPad|iPod/.test(navigator.userAgent) && !window.MSStream;
        }

        function isInStandaloneMode() {
            return window.navigator.standalone === true || window.matchMedia('(display-mode: standalone)').matches;
        }

        if (isIOS() && !isInStandaloneMode() && !sessionStorage.getItem('ios-banner-shown')) {
            const banner = document.createElement('div');
            banner.style.cssText = `
                position: fixed;
                bottom: 0;
                left: 0;
                right: 0;
                background: linear-gradient(135deg, #ff9800, #ff6f00);
                color: white;
                padding: 16px;
                text-align: center;
                font-size: 14px;
                box-shadow: 0 -2px 10px rgba(0,0,0,0.2);
                z-index: 999999;
            `;
            banner.innerHTML = `
                <div style="margin-bottom: 8px;">📱 홈 화면에 추가하세요!</div>
                <div style="font-size: 12px; opacity: 0.9;">
                    공유 버튼 ⎙ → "홈 화면에 추가" 선택
                </div>
                <button onclick="this.parentElement.remove(); sessionStorage.setItem('ios-banner-shown', 'true');" 
                        style="margin-top: 10px; background: white; color: #ff9800; border: none; padding: 8px 20px; border-radius: 20px; font-weight: bold; cursor: pointer;">
                    확인
                </button>
            `;
            document.body.appendChild(banner);
            
            setTimeout(() => {
                if (banner.parentElement) {
                    banner.remove();
                    sessionStorage.setItem('ios-banner-shown', 'true');
                }
            }, 30000);
        }
    </script>
</body>
</html>
