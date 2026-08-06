<!DOCTYPE html>
<html lang="en" class="h-full">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PulseLink - Public Interactive Social App</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['"Plus Jakarta Sans"', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            50: '#eef2ff',
                            100: '#e0e7ff',
                            500: '#6366f1',
                            600: '#4f46e5',
                            700: '#4338ca',
                        }
                    }
                }
            }
        }
    </script>
    <!-- Firebase SDKs -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, collection, doc, addDoc, updateDoc, deleteDoc, onSnapshot, query } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // Expose Firebase tools globally
        window.FirebaseSDK = {
            initializeApp, getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged,
            getFirestore, collection, doc, addDoc, updateDoc, deleteDoc, onSnapshot, query
        };
    </script>
</head>
<body class="h-full bg-slate-50 text-slate-900 font-sans antialiased selection:bg-brand-500 selection:text-white flex flex-col">

    <!-- Toast Notifications Container -->
    <div id="toast-container" class="fixed top-5 right-5 z-50 flex flex-col space-y-2 pointer-events-none"></div>

    <!-- Header Navbar -->
    <header class="sticky top-0 z-40 bg-white/80 backdrop-blur-md border-b border-slate-200">
        <div class="max-w-4xl mx-auto px-4 h-16 flex items-center justify-between">
            <div class="flex items-center space-x-3">
                <div class="w-10 h-10 rounded-xl bg-gradient-to-tr from-brand-600 to-indigo-400 flex items-center justify-center text-white shadow-md shadow-brand-500/20">
                    <i class="fa-solid fa-bolt text-lg"></i>
                </div>
                <div>
                    <h1 class="font-extrabold text-xl tracking-tight bg-gradient-to-r from-brand-600 to-indigo-500 bg-clip-text text-transparent">PulseLink</h1>
                    <p class="text-xs text-slate-400 font-medium">Public Global Feed</p>
                </div>
            </div>

            <div class="flex items-center space-x-3">
                <div id="connection-status" class="hidden sm:flex items-center space-x-2 px-3 py-1 bg-emerald-50 text-emerald-700 rounded-full text-xs font-semibold border border-emerald-200">
                    <span class="w-2 h-2 rounded-full bg-emerald-500 animate-pulse"></span>
                    <span>Live Connected</span>
                </div>
                <button onclick="openProfileModal()" class="flex items-center space-x-2 px-3 py-1.5 bg-slate-100 hover:bg-slate-200 text-slate-700 rounded-xl text-sm font-semibold transition">
                    <div id="user-avatar-preview" class="w-6 h-6 rounded-full bg-brand-500 text-white flex items-center justify-center text-xs font-bold">U</div>
                    <span id="user-name-preview" class="max-w-[100px] truncate">Guest</span>
                    <i class="fa-solid fa-pen text-xs text-slate-400"></i>
                </button>
            </div>
        </div>
    </header>

    <!-- Main Content Area -->
    <main class="flex-1 max-w-4xl w-full mx-auto px-4 py-6 grid grid-cols-1 md:grid-cols-4 gap-6">
        
        <!-- Left Sidebar / Navigation -->
        <aside class="hidden md:block md:col-span-1 space-y-4">
            <div class="bg-white rounded-2xl border border-slate-200/80 p-4 shadow-sm">
                <h3 class="text-xs font-bold uppercase tracking-wider text-slate-400 mb-3">Filter Topics</h3>
                <nav id="topic-filters" class="space-y-1">
                    <button onclick="filterByTopic('All')" class="topic-btn w-full flex items-center justify-between px-3 py-2 rounded-xl text-sm font-semibold bg-brand-50 text-brand-700 transition">
                        <span><i class="fa-solid fa-globe mr-2"></i> All Pulses</span>
                        <span id="count-all" class="text-xs px-2 py-0.5 bg-brand-100 rounded-full">0</span>
                    </button>
                    <button onclick="filterByTopic('Tech')" class="topic-btn w-full flex items-center justify-between px-3 py-2 rounded-xl text-sm font-medium text-slate-600 hover:bg-slate-100 transition">
                        <span><i class="fa-solid fa-code mr-2 text-blue-500"></i> Tech</span>
                    </button>
                    <button onclick="filterByTopic('Ideas')" class="topic-btn w-full flex items-center justify-between px-3 py-2 rounded-xl text-sm font-medium text-slate-600 hover:bg-slate-100 transition">
                        <span><i class="fa-solid fa-lightbulb mr-2 text-amber-500"></i> Ideas</span>
                    </button>
                    <button onclick="filterByTopic('Life')" class="topic-btn w-full flex items-center justify-between px-3 py-2 rounded-xl text-sm font-medium text-slate-600 hover:bg-slate-100 transition">
                        <span><i class="fa-solid fa-mug-hot mr-2 text-emerald-500"></i> Life</span>
                    </button>
                    <button onclick="filterByTopic('Art')" class="topic-btn w-full flex items-center justify-between px-3 py-2 rounded-xl text-sm font-medium text-slate-600 hover:bg-slate-100 transition">
                        <span><i class="fa-solid fa-palette mr-2 text-purple-500"></i> Art</span>
                    </button>
                </nav>
            </div>

            <div class="bg-gradient-to-br from-brand-600 to-indigo-700 rounded-2xl p-4 text-white shadow-md">
                <h4 class="font-bold text-sm mb-1"><i class="fa-solid fa-users mr-1"></i> Public Space</h4>
                <p class="text-xs text-brand-100 leading-relaxed mb-3">Share your voice with everyone online right now. Keep it friendly, positive, and collaborative!</p>
                <div class="text-[11px] bg-white/10 px-2 py-1 rounded-lg backdrop-blur-sm inline-block font-mono">
                    ID: <span id="my-user-id-display">Connecting...</span>
                </div>
            </div>
        </aside>

        <!-- Center Feed & Composer -->
        <section class="col-span-1 md:col-span-3 space-y-6">
            
            <!-- Post Composer Box -->
            <div class="bg-white rounded-2xl border border-slate-200/80 p-4 sm:p-5 shadow-sm">
                <form id="post-form" onsubmit="handleCreatePost(event)">
                    <div class="flex items-start space-x-3">
                        <div id="composer-avatar" class="w-10 h-10 rounded-full bg-brand-500 text-white flex items-center justify-center font-bold text-sm shrink-0">U</div>
                        <div class="flex-1">
                            <textarea id="post-content" rows="3" placeholder="What's happening in your world right now?" required
                                class="w-full resize-none border-0 focus:ring-0 text-slate-800 placeholder-slate-400 text-sm focus:outline-none"></textarea>
                            
                            <!-- Optional Poll Creator Section -->
                            <div id="poll-creator-container" class="hidden mt-3 p-3 bg-slate-50 rounded-xl border border-slate-200 space-y-2">
                                <div class="flex items-center justify-between">
                                    <span class="text-xs font-bold text-slate-500 uppercase">Create a Poll</span>
                                    <button type="button" onclick="togglePollCreator()" class="text-slate-400 hover:text-red-500 text-xs"><i class="fa-solid fa-xmark"></i></button>
                                </div>
                                <input type="text" id="poll-question" placeholder="Ask a question..." class="w-full px-3 py-1.5 bg-white border border-slate-200 rounded-lg text-xs focus:outline-none focus:border-brand-500">
                                <div class="grid grid-cols-2 gap-2">
                                    <input type="text" placeholder="Option 1" class="poll-option-input px-3 py-1.5 bg-white border border-slate-200 rounded-lg text-xs focus:outline-none focus:border-brand-500">
                                    <input type="text" placeholder="Option 2" class="poll-option-input px-3 py-1.5 bg-white border border-slate-200 rounded-lg text-xs focus:outline-none focus:border-brand-500">
                                </div>
                            </div>

                            <div class="flex items-center justify-between pt-3 border-t border-slate-100 mt-2">
                                <div class="flex items-center space-x-2">
                                    <select id="post-topic" class="px-2.5 py-1 bg-slate-100 hover:bg-slate-200 text-slate-700 rounded-lg text-xs font-semibold border-0 focus:ring-2 focus:ring-brand-500 cursor-pointer">
                                        <option value="Tech">💻 Tech</option>
                                        <option value="Ideas">💡 Ideas</option>
                                        <option value="Life" selected>☕ Life</option>
                                        <option value="Art">🎨 Art</option>
                                    </select>
                                    <button type="button" onclick="togglePollCreator()" class="p-2 text-slate-500 hover:text-brand-600 hover:bg-slate-100 rounded-lg text-sm transition" title="Add Poll">
                                        <i class="fa-solid fa-square-poll-horizontal"></i>
                                    </button>
                                </div>
                                <button type="submit" id="submit-post-btn" class="px-5 py-2 bg-brand-600 hover:bg-brand-700 text-white font-semibold rounded-xl text-sm shadow-md shadow-brand-500/20 transition flex items-center space-x-2">
                                    <span>Publish Pulse</span>
                                    <i class="fa-solid fa-paper-plane text-xs"></i>
                                </button>
                            </div>
                        </div>
                    </div>
                </form>
            </div>

            <!-- Feed Header & Search -->
            <div class="flex items-center justify-between">
                <div class="flex items-center space-x-2">
                    <h2 class="font-bold text-slate-800 text-lg">Global Feed</h2>
                    <span id="active-filter-badge" class="px-2.5 py-0.5 bg-brand-100 text-brand-700 rounded-full text-xs font-semibold">All</span>
                </div>
                <div class="relative">
                    <i class="fa-solid fa-search absolute left-3 top-1/2 -translate-y-1/2 text-slate-400 text-xs"></i>
                    <input type="text" id="search-input" oninput="handleSearch(this.value)" placeholder="Search pulses..." 
                        class="pl-8 pr-4 py-1.5 bg-white border border-slate-200 rounded-xl text-xs focus:outline-none focus:border-brand-500 w-44 sm:w-60">
                </div>
            </div>

            <!-- Posts Container -->
            <div id="posts-feed" class="space-y-4">
                <!-- Loading Skeleton -->
                <div class="bg-white rounded-2xl border border-slate-200/80 p-5 space-y-3 animate-pulse">
                    <div class="flex items-center space-x-3">
                        <div class="w-10 h-10 bg-slate-200 rounded-full"></div>
                        <div class="space-y-1.5">
                            <div class="w-28 h-4 bg-slate-200 rounded"></div>
                            <div class="w-20 h-3 bg-slate-200 rounded"></div>
                        </div>
                    </div>
                    <div class="space-y-2 pt-2">
                        <div class="w-full h-4 bg-slate-200 rounded"></div>
                        <div class="w-3/4 h-4 bg-slate-200 rounded"></div>
                    </div>
                </div>
            </div>

        </section>

    </main>

    <!-- Profile Customization Modal -->
    <div id="profile-modal" class="fixed inset-0 z-50 bg-slate-900/50 backdrop-blur-sm hidden flex items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-md w-full p-6 space-y-5 shadow-2xl border border-slate-100 animate-in fade-in zoom-in duration-200">
            <div class="flex items-center justify-between">
                <h3 class="font-extrabold text-lg text-slate-800">Customize Your Profile</h3>
                <button onclick="closeProfileModal()" class="w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 flex items-center justify-center text-slate-500 transition">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <div class="space-y-4">
                <div>
                    <label class="block text-xs font-bold text-slate-500 uppercase mb-1.5">Display Name</label>
                    <input type="text" id="modal-name-input" maxlength="25" placeholder="Enter your name..."
                        class="w-full px-4 py-2.5 bg-slate-50 border border-slate-200 rounded-xl text-sm focus:outline-none focus:border-brand-500 font-medium">
                </div>
                <div>
                    <label class="block text-xs font-bold text-slate-500 uppercase mb-1.5">Choose Avatar Emoji</label>
                    <div class="grid grid-cols-6 gap-2" id="avatar-emoji-picker">
                        <button type="button" onclick="selectAvatarEmoji('🚀')" class="emoji-opt p-3 rounded-xl bg-slate-50 hover:bg-brand-50 hover:border-brand-500 border border-slate-200 text-lg transition">🚀</button>
                        <button type="button" onclick="selectAvatarEmoji('🦊')" class="emoji-opt p-3 rounded-xl bg-slate-50 hover:bg-brand-50 hover:border-brand-500 border border-slate-200 text-lg transition">🦊</button>
                        <button type="button" onclick="selectAvatarEmoji('🎧')" class="emoji-opt p-3 rounded-xl bg-slate-50 hover:bg-brand-50 hover:border-brand-500 border border-slate-200 text-lg transition">🎧</button>
                        <button type="button" onclick="selectAvatarEmoji('🌟')" class="emoji-opt p-3 rounded-xl bg-slate-50 hover:bg-brand-50 hover:border-brand-500 border border-slate-200 text-lg transition">🌟</button>
                        <button type="button" onclick="selectAvatarEmoji('☕')" class="emoji-opt p-3 rounded-xl bg-slate-50 hover:bg-brand-50 hover:border-brand-500 border border-slate-200 text-lg transition">☕</button>
                        <button type="button" onclick="selectAvatarEmoji('🎨')" class="emoji-opt p-3 rounded-xl bg-slate-50 hover:bg-brand-50 hover:border-brand-500 border border-slate-200 text-lg transition">🎨</button>
                    </div>
                </div>
            </div>
            <div class="flex space-x-3 pt-2">
                <button onclick="closeProfileModal()" class="flex-1 py-2.5 bg-slate-100 hover:bg-slate-200 text-slate-700 font-semibold rounded-xl text-sm transition">Cancel</button>
                <button onclick="saveProfile()" class="flex-1 py-2.5 bg-brand-600 hover:bg-brand-700 text-white font-semibold rounded-xl text-sm shadow-md shadow-brand-500/20 transition">Save Profile</button>
            </div>
        </div>
    </div>

    <!-- Application Script -->
    <script>
        // State management
        let currentUser = {
            uid: null,
            name: 'User_' + Math.floor(Math.random() * 9000 + 1000),
            avatar: '🚀'
        };

        let db = null;
        let auth = null;
        let appId = typeof __app_id !== 'undefined' ? __app_id : 'default-pulselink-app';
        let allPosts = [];
        let currentTopicFilter = 'All';
        let searchQuery = '';
        let isPollActive = false;

        // Initialize Firebase on load
        window.addEventListener('DOMContentLoaded', async () => {
            // Load local profile if saved previously
            const savedProfile = localStorage.getItem('pulselink_user_profile');
            if (savedProfile) {
                try { currentUser = JSON.parse(savedProfile); } catch(e){}
            }
            updateUserUI();

            try {
                if (typeof __firebase_config !== 'undefined' && window.FirebaseSDK) {
                    const { initializeApp, getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged, getFirestore } = window.FirebaseSDK;
                    const firebaseConfig = JSON.parse(__firebase_config);
                    const app = initializeApp(firebaseConfig);
                    auth = getAuth(app);
                    db = getFirestore(app);

                    // Authentication protocol
                    if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
                        await signInWithCustomToken(auth, __initial_auth_token);
                    } else {
                        await signInAnonymously(auth);
                    }

                    onAuthStateChanged(auth, (user) => {
                        if (user) {
                            currentUser.uid = user.uid;
                            document.getElementById('my-user-id-display').innerText = user.uid.substring(0, 8) + '...';
                            initFirestoreListener();
                        }
                    });
                } else {
                    // Fallback local mode demo if no firebase config
                    showToast("Running in offline demo mode. Setup Firebase for full cloud sync.", "info");
                    loadMockData();
                }
            } catch (err) {
                console.error("Initialization error:", err);
                showToast("Connected in local storage mode.", "info");
                loadMockData();
            }
        });

        // Toast notifications
        function showToast(message, type = 'success') {
            const container = document.getElementById('toast-container');
            const toast = document.createElement('div');
            const bgClass = type === 'success' ? 'bg-slate-900 text-white' : type === 'info' ? 'bg-brand-600 text-white' : 'bg-red-600 text-white';
            toast.className = `${bgClass} px-4 py-3 rounded-xl text-xs font-medium shadow-lg pointer-events-auto flex items-center space-x-2 transition transform translate-y-2 opacity-0`;
            toast.innerHTML = `<i class="fa-solid fa-circle-info"></i><span>${message}</span>`;
            container.appendChild(toast);
            setTimeout(() => { toast.classList.remove('translate-y-2', 'opacity-0'); }, 10);
            setTimeout(() => {
                toast.classList.add('translate-y-2', 'opacity-0');
                setTimeout(() => toast.remove(), 300);
            }, 3500);
        }

        // Profile UI updates
        function updateUserUI() {
            document.getElementById('user-name-preview').innerText = currentUser.name;
            document.getElementById('user-avatar-preview').innerText = currentUser.avatar;
            document.getElementById('composer-avatar').innerTex