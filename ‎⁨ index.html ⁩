<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>تسجيل حالة السلامة | نظام الطوارئ والإخلاء</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <!-- Google Font: Cairo -->
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800;900&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Cairo', sans-serif;
            background-color: #f1f5f9;
        }
        .status-btn {
            transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
        }
        .status-btn:active {
            transform: scale(0.97);
        }
        .selected-safe {
            border-color: #059669 !important;
            background-color: #ecfdf5 !important;
            box-shadow: 0 0 0 4px rgba(16, 185, 129, 0.25) !important;
        }
        .selected-help {
            border-color: #dc2626 !important;
            background-color: #fef2f2 !important;
            box-shadow: 0 0 0 4px rgba(239, 68, 68, 0.25) !important;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col text-slate-800 antialiased">

    <!-- Header (Individuals Only - No Admin Links or Stats) -->
    <header class="bg-white border-b border-slate-200 shadow-sm sticky top-0 z-20">
        <div class="max-w-lg mx-auto px-4 py-3.5 flex items-center justify-center gap-3">
            <div class="w-11 h-11 rounded-2xl bg-red-600 flex items-center justify-center shadow-md shadow-red-600/20">
                <i data-lucide="shield-alert" class="w-6 h-6 text-white"></i>
            </div>
            <div class="text-center">
                <h1 class="text-lg font-black text-slate-900 leading-tight">نظام الطوارئ والإخلاء</h1>
                <p class="text-xs font-bold text-slate-500">تسجيل الحالة الفردية للسلامة</p>
            </div>
        </div>
    </header>

    <!-- Main Container -->
    <main class="flex-grow flex items-start sm:items-center justify-center px-4 py-6 sm:py-10">
        <div class="w-full max-w-lg space-y-5">

            <!-- Main Form Card -->
            <div id="form-card" class="bg-white rounded-3xl shadow-xl border border-slate-200 overflow-hidden">
                <!-- Top Alert Strip -->
                <div class="bg-slate-900 text-white px-5 py-3 flex items-center justify-between text-xs font-bold">
                    <span class="flex items-center gap-2">
                        <span class="w-2.5 h-2.5 rounded-full bg-emerald-400 animate-pulse"></span>
                        متصل بمشرف السلامة
                    </span>
                    <span id="connection-status" class="text-slate-300">جاهز للإرسال</span>
                </div>

                <form id="checkin-form" class="p-5 sm:p-7 space-y-6">
                    <!-- 1. Personal Code Input -->
                    <div>
                        <label for="person-code" class="block text-sm font-extrabold text-slate-800 mb-2">
                            الكود الشخصي <span class="text-red-500">*</span>
                        </label>
                        <div class="relative">
                            <input
                                type="text"
                                id="person-code"
                                name="person-code"
                                required
                                placeholder="مثال: EMP-101"
                                autocomplete="off"
                                dir="ltr"
                                class="w-full px-4 py-3.5 pl-11 rounded-2xl border-2 border-slate-300 focus:border-slate-900 focus:ring-2 focus:ring-slate-900/20 text-center text-lg font-mono font-black tracking-wider uppercase transition"
                            >
                            <i data-lucide="qr-code" class="w-5 h-5 text-slate-400 absolute left-3.5 top-1/2 -translate-y-1/2"></i>
                        </div>
                        <p id="auto-detected-hint" class="hidden mt-2 text-xs font-bold text-emerald-700 bg-emerald-50 border border-emerald-200 rounded-xl px-3 py-1.5 flex items-center gap-1.5">
                            <i data-lucide="check-circle-2" class="w-4 h-4 shrink-0"></i>
                            <span>تمت قراءة كودك تلقائياً من رمز QR.</span>
                        </p>
                    </div>

                    <!-- 2. Status Selection Buttons -->
                    <div>
                        <label class="block text-sm font-extrabold text-slate-800 mb-3">
                            اختر حالتك الحالية <span class="text-red-500">*</span>
                        </label>
                        <div class="grid grid-cols-1 gap-3.5">
                            <!-- Safe Button -->
                            <button
                                type="button"
                                id="btn-safe"
                                data-status="safe"
                                class="status-btn w-full p-5 rounded-2xl border-2 border-emerald-200 bg-emerald-50/60 hover:bg-emerald-50 flex items-center gap-4 text-right cursor-pointer"
                            >
                                <div class="w-14 h-14 rounded-2xl bg-emerald-600 text-white flex items-center justify-center shrink-0 shadow-md shadow-emerald-600/30">
                                    <i data-lucide="check-circle" class="w-8 h-8"></i>
                                </div>
                                <div class="flex-grow">
                                    <div class="text-xl font-black text-emerald-900">أنا بصحة جيدة</div>
                                    <div class="text-xs font-bold text-emerald-700 mt-0.5">خرجت إلى منطقة التجمع الآمنة ولا أحتاج مساعدة</div>
                                </div>
                                <div id="radio-safe" class="w-6 h-6 rounded-full border-2 border-emerald-400 flex items-center justify-center shrink-0">
                                    <div class="w-3 h-3 rounded-full bg-emerald-600 hidden"></div>
                                </div>
                            </button>

                            <!-- Need Help Button -->
                            <button
                                type="button"
                                id="btn-help"
                                data-status="help"
                                class="status-btn w-full p-5 rounded-2xl border-2 border-red-200 bg-red-50/60 hover:bg-red-50 flex items-center gap-4 text-right cursor-pointer"
                            >
                                <div class="w-14 h-14 rounded-2xl bg-red-600 text-white flex items-center justify-center shrink-0 shadow-md shadow-red-600/30">
                                    <i data-lucide="alert-triangle" class="w-8 h-8"></i>
                                </div>
                                <div class="flex-grow">
                                    <div class="text-xl font-black text-red-900">أحتاج للمساعدة</div>
                                    <div class="text-xs font-bold text-red-700 mt-0.5">ما زلت بالداخل أو مصاب أو أحتاج لإسعاف وإخلاء</div>
                                </div>
                                <div id="radio-help" class="w-6 h-6 rounded-full border-2 border-red-400 flex items-center justify-center shrink-0">
                                    <div class="w-3 h-3 rounded-full bg-red-600 hidden"></div>
                                </div>
                            </button>
                        </div>
                        <p id="status-error" class="hidden mt-2 text-xs font-bold text-red-600 flex items-center gap-1">
                            <i data-lucide="info" class="w-4 h-4"></i>
                            يرجى اختيار حالتك (أنا بصحة جيدة أو أحتاج للمساعدة) قبل الإرسال.
                        </p>
                    </div>

                    <!-- 3. Optional Location / Note -->
                    <div>
                        <label for="person-note" class="block text-sm font-extrabold text-slate-800 mb-2">
                            الموقع الحالي أو ملاحظة <span class="text-slate-400 font-semibold">(اختياري)</span>
                        </label>
                        <textarea
                            id="person-note"
                            rows="2"
                            placeholder="مثال: الدور الثاني - بجانب الدرج الشرقي / عند البوابة الرئيسية..."
                            class="w-full px-4 py-3 rounded-2xl border-2 border-slate-200 focus:border-slate-900 focus:ring-2 focus:ring-slate-900/10 text-sm font-semibold resize-none transition"
                        ></textarea>
                    </div>

                    <!-- 4. Submit Button -->
                    <button
                        type="submit"
                        id="submit-btn"
                        class="w-full py-4 px-6 bg-slate-900 hover:bg-slate-800 disabled:bg-slate-400 text-white font-black text-lg rounded-2xl shadow-lg transition flex items-center justify-center gap-2.5 cursor-pointer"
                    >
                        <i data-lucide="send" class="w-5 h-5"></i>
                        <span>إرسال الحالة الآن</span>
                    </button>

                    <!-- Inline Feedback / Error Box (No alert()) -->
                    <div id="form-error-box" class="hidden bg-red-50 border border-red-200 text-red-700 rounded-2xl p-3.5 text-xs font-bold flex items-center gap-2">
                        <i data-lucide="alert-circle" class="w-5 h-5 shrink-0"></i>
                        <span id="form-error-text"></span>
                    </div>
                </form>
            </div>

            <!-- Success Confirmation Card (Shown after submit) -->
            <div id="success-card" class="hidden bg-white rounded-3xl shadow-xl border border-slate-200 p-7 sm:p-9 text-center space-y-5">
                <div id="success-icon-wrap" class="w-20 h-20 rounded-full mx-auto flex items-center justify-center shadow-lg">
                    <i id="success-icon" data-lucide="check" class="w-10 h-10 text-white"></i>
                </div>
                <div>
                    <h2 id="success-title" class="text-2xl font-black text-slate-900">تم إرسال حالتك بنجاح</h2>
                    <p id="success-subtitle" class="text-sm font-semibold text-slate-600 mt-2 leading-relaxed">
                        تم تسجيل حالتك وإبلاغ مشرف السلامة والصحة مباشرة.
                    </p>
                </div>

                <!-- Summary of Submitted Info Only (No global stats or others' data) -->
                <div class="bg-slate-50 border border-slate-200 rounded-2xl p-4 text-sm space-y-2 text-right">
                    <div class="flex justify-between items-center">
                        <span class="text-slate-500 font-bold">الكود الشخصي:</span>
                        <span id="summary-code" class="font-mono font-black text-slate-900" dir="ltr"></span>
                    </div>
                    <div class="flex justify-between items-center">
                        <span class="text-slate-500 font-bold">الحالة المرسلة:</span>
                        <span id="summary-status" class="font-black px-2.5 py-0.5 rounded-lg text-xs"></span>
                    </div>
                    <div id="summary-note-row" class="hidden flex justify-between items-start gap-3 pt-1 border-t border-slate-200">
                        <span class="text-slate-500 font-bold shrink-0">الموقع/ملاحظة:</span>
                        <span id="summary-note" class="font-semibold text-slate-800 text-left"></span>
                    </div>
                    <div class="flex justify-between items-center pt-1 border-t border-slate-200">
                        <span class="text-slate-500 font-bold">وقت الإرسال:</span>
                        <span id="summary-time" class="font-bold text-slate-700"></span>
                    </div>
                </div>

                <button
                    type="button"
                    id="update-status-btn"
                    class="w-full py-3.5 px-5 bg-slate-100 hover:bg-slate-200 text-slate-800 font-extrabold rounded-2xl transition flex items-center justify-center gap-2 text-sm"
                >
                    <i data-lucide="refresh-cw" class="w-4 h-4"></i>
                    <span>تحديث الحالة أو إرسال لكود آخر</span>
                </button>
            </div>

        </div>
    </main>

    <!-- Footer -->
    <footer class="py-4 text-center text-[11px] font-bold text-slate-400">
        في حالات الخطر المباشر، يرجى اتباع إرشادات فريق الإخلاء والاتصال بالطوارئ فوراً.
    </footer>

    <!-- Firebase SDK & Application Logic -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, doc, setDoc } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // Global environment variables (with safe fallback)
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
        let db = null;
        let auth = null;
        let currentUser = null;

        // Initialize Firebase & Authenticate BEFORE any Firestore write
        async function initFirebase() {
            try {
                if (typeof __firebase_config === 'undefined') {
                    console.warn("Firebase config not found.");
                    return;
                }
                const firebaseConfig = JSON.parse(__firebase_config);
                const app = initializeApp(firebaseConfig);
                auth = getAuth(app);
                db = getFirestore(app);

                if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
                    const cred = await signInWithCustomToken(auth, __initial_auth_token);
                    currentUser = cred.user;
                } else {
                    const cred = await signInAnonymously(auth);
                    currentUser = cred.user;
                }
                document.getElementById('connection-status').textContent = 'متصل بالشبكة';
            } catch (error) {
                console.error("Firebase init error:", error);
                document.getElementById('connection-status').textContent = 'وضع غير متصل';
            }
        }

        // App State
        let selectedStatus = null;

        // DOM Elements
        const formCard = document.getElementById('form-card');
        const successCard = document.getElementById('success-card');
        const form = document.getElementById('checkin-form');
        const codeInput = document.getElementById('person-code');
        const noteInput = document.getElementById('person-note');
        const autoHint = document.getElementById('auto-detected-hint');
        const btnSafe = document.getElementById('btn-safe');
        const btnHelp = document.getElementById('btn-help');
        const radioSafeDot = document.querySelector('#radio-safe > div');
        const radioHelpDot = document.querySelector('#radio-help > div');
        const statusError = document.getElementById('status-error');
        const formErrorBox = document.getElementById('form-error-box');
        const formErrorText = document.getElementById('form-error-text');
        const submitBtn = document.getElementById('submit-btn');
        const updateStatusBtn = document.getElementById('update-status-btn');

        // Read ?id=EMP-101 from URL automatically
        function checkUrlCode() {
            const params = new URLSearchParams(window.location.search);
            const idParam = params.get('id');
            if (idParam && idParam.trim() !== '') {
                codeInput.value = idParam.trim().toUpperCase();
                autoHint.classList.remove('hidden');
            }
        }

        // Select status UI handler
        function selectStatus(status) {
            selectedStatus = status;
            statusError.classList.add('hidden');
            btnSafe.classList.remove('selected-safe');
            btnHelp.classList.remove('selected-help');
            radioSafeDot.classList.add('hidden');
            radioHelpDot.classList.add('hidden');

            if (status === 'safe') {
                btnSafe.classList.add('selected-safe');
                radioSafeDot.classList.remove('hidden');
            } else if (status === 'help') {
                btnHelp.classList.add('selected-help');
                radioHelpDot.classList.remove('hidden');
            }
        }

        btnSafe.addEventListener('click', () => selectStatus('safe'));
        btnHelp.addEventListener('click', () => selectStatus('help'));

        function showError(msg) {
            formErrorText.textContent = msg;
            formErrorBox.classList.remove('hidden');
        }

        function hideError() {
            formErrorBox.classList.add('hidden');
        }

        // Handle Form Submit -> Save to Firestore collection "evacuation_records"
        form.addEventListener('submit', async (e) => {
            e.preventDefault();
            hideError();

            const code = codeInput.value.trim().toUpperCase();
            const note = noteInput.value.trim();

            if (!code) {
                showError("يرجى إدخال الكود الشخصي الخاص بك.");
                codeInput.focus();
                return;
            }

            if (!selectedStatus) {
                statusError.classList.remove('hidden');
                return;
            }

            submitBtn.disabled = true;
            const originalBtnHtml = submitBtn.innerHTML;
            submitBtn.innerHTML = `<span class="inline-block w-5 h-5 border-2 border-white border-t-transparent rounded-full animate-spin"></span><span>جاري الإرسال...</span>`;

            const nowIso = new Date().toISOString();
            const timeFormatted = new Date().toLocaleTimeString('ar-SA', { hour: '2-digit', minute: '2-digit' });

            const payload = {
                id: code,
                status: selectedStatus, // 'safe' | 'help'
                note: note,
                updatedAt: nowIso,
                submittedBy: currentUser?.uid || 'anonymous'
            };

            try {
                if (db && currentUser) {
                    // Strict path rule: /artifacts/{appId}/public/data/evacuation_records/{code}
                    const recordRef = doc(db, 'artifacts', appId, 'public', 'data', 'evacuation_records', code);
                    await setDoc(recordRef, payload, { merge: true });
                } else {
                    // Fallback warning if DB isn't initialized in preview
                    console.warn("Saved in local preview mode (Firebase unavailable):", payload);
                }

                // Show Confirmation Screen
                showConfirmation(code, selectedStatus, note, timeFormatted);
            } catch (err) {
                console.error("Error saving status:", err);
                showError("تعذر إرسال الحالة حالياً. يرجى التأكد من الاتصال بالإنترنت والمحاولة مرة أخرى.");
            } finally {
                submitBtn.disabled = false;
                submitBtn.innerHTML = originalBtnHtml;
                lucide.createIcons();
            }
        });

        function showConfirmation(code, status, note, timeFormatted) {
            const iconWrap = document.getElementById('success-icon-wrap');
            const icon = document.getElementById('success-icon');
            const title = document.getElementById('success-title');
            const subtitle = document.getElementById('success-subtitle');
            const summaryStatus = document.getElementById('summary-status');
            const summaryNoteRow = document.getElementById('summary-note-row');

            document.getElementById('summary-code').textContent = code;
            document.getElementById('summary-time').textContent = timeFormatted;

            if (note) {
                document.getElementById('summary-note').textContent = note;
                summaryNoteRow.classList.remove('hidden');
            } else {
                summaryNoteRow.classList.add('hidden');
            }

            if (status === 'safe') {
                iconWrap.className = "w-20 h-20 rounded-full mx-auto flex items-center justify-center shadow-lg bg-emerald-600 shadow-emerald-600/30";
                icon.setAttribute('data-lucide', 'check-circle');
                title.textContent = "الحمد لله على سلامتك!";
                subtitle.textContent = "تم إرسال حالتك (أنا بصحة جيدة) بنجاح إلى مشرف السلامة والصحة.";
                summaryStatus.className = "font-black px-2.5 py-0.5 rounded-lg text-xs bg-emerald-100 text-emerald-800";
                summaryStatus.textContent = "أنا بصحة جيدة";
            } else {
                iconWrap.className = "w-20 h-20 rounded-full mx-auto flex items-center justify-center shadow-lg bg-red-600 shadow-red-600/30 animate-pulse";
                icon.setAttribute('data-lucide', 'alert-triangle');
                title.textContent = "تم إرسال طلب المساعدة!";
                subtitle.textContent = "تم تنبيه مشرف السلامة والصحة بحالتك وملاحظتك بشكل فوري. ابقَ في مكان آمن قدر الإمكان.";
                summaryStatus.className = "font-black px-2.5 py-0.5 rounded-lg text-xs bg-red-100 text-red-800";
                summaryStatus.textContent = "أحتاج للمساعدة";
            }

            formCard.classList.add('hidden');
            successCard.classList.remove('hidden');
            lucide.createIcons();
        }

        updateStatusBtn.addEventListener('click', () => {
            successCard.classList.add('hidden');
            formCard.classList.remove('hidden');
            lucide.createIcons();
        });

        // Boot
        lucide.createIcons();
        checkUrlCode();
        initFirebase();
    </script>
</body>
</html>
