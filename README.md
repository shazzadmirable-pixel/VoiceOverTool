[index.html](https://github.com/user-attachments/files/35614280/index.html)
<!DOCTYPE html>
<html lang="en" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Viral Voice Studio — AI Voiceover & TTS Generator</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&family=JetBrains+Mono:wght@500;600;700&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        mono: ['JetBrains Mono', 'monospace']
                    }
                }
            }
        };
    </script>
    <style>
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: rgba(15, 23, 42, 0.5);
        }
        ::-webkit-scrollbar-thumb {
            background: rgba(100, 116, 139, 0.5);
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: rgba(148, 163, 184, 0.8);
        }
        input[type="range"] {
            accent-color: #6366f1;
        }
        .karaoke-active {
            background: linear-gradient(135deg, rgba(99, 102, 241, 0.35), rgba(217, 70, 239, 0.25));
            color: #ffffff;
            border-color: rgba(165, 180, 252, 0.65);
            transform: scale(1.04);
        }
    </style>
</head>
<body class="bg-slate-950 text-slate-100 min-h-screen font-sans antialiased selection:bg-indigo-500 selection:text-white overflow-x-hidden">
    <!-- Compact Top Studio Header -->
    <header class="border-b border-slate-800/80 bg-slate-900/90 backdrop-blur-md sticky top-0 z-30">
        <div class="max-w-7xl mx-auto px-3 sm:px-5 py-2 flex flex-wrap items-center justify-between gap-2">
            <div class="flex items-center gap-2.5">
                <div class="w-8 h-8 rounded-lg bg-gradient-to-br from-indigo-500 via-purple-500 to-fuchsia-500 flex items-center justify-center shadow-md shadow-indigo-500/20">
                    <svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M12 3v18m-4-14v10m8-12v14m4-9v4M4 9v4"></path>
                    </svg>
                </div>
                <div class="flex items-center gap-2 flex-wrap">
                    <h1 class="text-sm sm:text-base font-extrabold tracking-tight text-white">Viral Voice Studio</h1>
                    <span class="hidden sm:inline-block text-[10px] font-semibold px-2 py-0.5 rounded-full bg-indigo-500/15 text-indigo-300 border border-indigo-500/30">
                        Compact TTS
                    </span>
                </div>
            </div>

            <div class="flex items-center gap-1.5 sm:gap-2">
                <button id="apiKeyBtn" type="button" class="px-2.5 py-1.5 rounded-lg text-[11px] font-semibold bg-slate-800 hover:bg-slate-700 text-amber-200 border border-slate-700 transition cursor-pointer" title="Local Chrome file:// ke liye Gemini API Key set karein">
                    API Key
                </button>
                <button id="loadInspiringBtn" type="button" class="px-2.5 py-1.5 rounded-lg text-[11px] font-semibold bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-700 transition cursor-pointer">
                    Inspiring
                </button>
                <button id="loadViralHookBtn" type="button" class="px-2.5 py-1.5 rounded-lg text-[11px] font-semibold bg-slate-800 hover:bg-slate-700 text-indigo-200 border border-slate-700 transition cursor-pointer">
                    Larry Hook
                </button>
                <button id="downloadWavBtn" type="button" disabled class="px-3 py-1.5 rounded-lg text-[11px] font-bold bg-emerald-500 disabled:bg-slate-800 disabled:text-slate-500 hover:bg-emerald-400 text-slate-950 transition flex items-center gap-1 cursor-pointer disabled:cursor-not-allowed">
                    <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.3" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M4 16v2a2 2 0 002 2h12a2 2 0 002-2v-2M7 10l5 5m0 0l5-5m-5 5V3"></path>
                    </svg>
                    .WAV
                </button>
            </div>
        </div>
    </header>

    <!-- Single-Page Compact Studio Layout -->
    <main class="max-w-7xl mx-auto px-3 sm:px-5 py-3 grid grid-cols-1 lg:grid-cols-12 gap-3.5 items-start">
        <!-- Left Controls (7 Columns) -->
        <section class="lg:col-span-7 space-y-3">
            <!-- Voice Persona, Tone & Vocal Direction -->
            <div class="bg-slate-900/90 border border-slate-800 rounded-xl p-3 sm:p-3.5 shadow-lg space-y-2.5">
                <div class="flex items-center justify-between gap-2">
                    <h2 class="text-[11px] font-bold uppercase tracking-wider text-indigo-400">1. Voice &amp; Tone</h2>
                    <span id="selectedVoiceBadge" class="text-[11px] font-semibold px-2 py-0.5 rounded-md bg-indigo-500/15 text-indigo-200 border border-indigo-500/30">
                        Voice: Larry (Reels Male)
                    </span>
                </div>

                <!-- Compact 4x2 Voice Grid -->
                <div class="grid grid-cols-2 sm:grid-cols-4 gap-1.5">
                    <button type="button" data-voice="Larry" class="voice-card text-left px-2.5 py-1.5 rounded-lg border border-indigo-400 bg-indigo-500/15 transition cursor-pointer">
                        <div class="text-[11px] font-extrabold text-white flex items-center justify-between gap-1">
                            <span>Larry</span>
                            <span class="text-[9px] px-1 rounded bg-amber-500/20 text-amber-300">Reels</span>
                        </div>
                        <div class="text-[10px] text-indigo-200 truncate">High-Energy Host</div>
                    </button>

                    <button type="button" data-voice="Aarav (Boy)" class="voice-card text-left px-2.5 py-1.5 rounded-lg border border-slate-800 bg-slate-950/70 hover:border-slate-600 transition cursor-pointer">
                        <div class="text-[11px] font-extrabold text-white flex items-center justify-between gap-1">
                            <span>Aarav</span>
                            <span class="text-[9px] px-1 rounded bg-sky-500/20 text-sky-300">8yo Boy</span>
                        </div>
                        <div class="text-[10px] text-slate-400 truncate">Bright Kid Boy</div>
                    </button>

                    <button type="button" data-voice="Anaya (Girl)" class="voice-card text-left px-2.5 py-1.5 rounded-lg border border-slate-800 bg-slate-950/70 hover:border-slate-600 transition cursor-pointer">
                        <div class="text-[11px] font-extrabold text-white flex items-center justify-between gap-1">
                            <span>Anaya</span>
                            <span class="text-[9px] px-1 rounded bg-pink-500/20 text-pink-300">7yo Girl</span>
                        </div>
                        <div class="text-[10px] text-slate-400 truncate">Sweet Kid Girl</div>
                    </button>

                    <button type="button" data-voice="Kore" class="voice-card text-left px-2.5 py-1.5 rounded-lg border border-slate-800 bg-slate-950/70 hover:border-slate-600 transition cursor-pointer">
                        <div class="text-[11px] font-extrabold text-white">Kore</div>
                        <div class="text-[10px] text-slate-400 truncate">Warm Female</div>
                    </button>

                    <button type="button" data-voice="Fenrir" class="voice-card text-left px-2.5 py-1.5 rounded-lg border border-slate-800 bg-slate-950/70 hover:border-slate-600 transition cursor-pointer">
                        <div class="text-[11px] font-extrabold text-white">Fenrir</div>
                        <div class="text-[10px] text-slate-400 truncate">Deep Male</div>
                    </button>

                    <button type="button" data-voice="Puck" class="voice-card text-left px-2.5 py-1.5 rounded-lg border border-slate-800 bg-slate-950/70 hover:border-slate-600 transition cursor-pointer">
                        <div class="text-[11px] font-extrabold text-white">Puck</div>
                        <div class="text-[10px] text-slate-400 truncate">Punchy Host</div>
                    </button>

                    <button type="button" data-voice="Aoede" class="voice-card text-left px-2.5 py-1.5 rounded-lg border border-slate-800 bg-slate-950/70 hover:border-slate-600 transition cursor-pointer">
                        <div class="text-[11px] font-extrabold text-white">Aoede</div>
                        <div class="text-[10px] text-slate-400 truncate">Clear Explainer</div>
                    </button>

                    <button type="button" data-voice="Charon" class="voice-card text-left px-2.5 py-1.5 rounded-lg border border-slate-800 bg-slate-950/70 hover:border-slate-600 transition cursor-pointer">
                        <div class="text-[11px] font-extrabold text-white">Charon</div>
                        <div class="text-[10px] text-slate-400 truncate">Calm Documentary</div>
                    </button>
                </div>

                <!-- Tone & Vocal Direction Row -->
                <div class="grid grid-cols-1 sm:grid-cols-12 gap-2">
                    <div class="sm:col-span-5">
                        <select id="toneSelect" aria-label="Delivery Tone" class="w-full rounded-lg bg-slate-950/80 border border-slate-700 text-xs text-slate-100 px-2.5 py-1.5 outline-none focus:border-indigo-400 cursor-pointer">
                            <option value="High-Energy Viral Hook">Tone: High-Energy Hook</option>
                            <option value="Emotional & Inspiring">Tone: Emotional &amp; Inspiring</option>
                            <option value="Dramatic & Suspenseful">Tone: Dramatic &amp; Suspenseful</option>
                            <option value="Friendly Conversational">Tone: Friendly Conversational</option>
                            <option value="Calm Documentary">Tone: Calm Documentary</option>
                            <option value="Natural">Tone: Natural</option>
                        </select>
                        <p id="toneChangeHint" class="hidden text-[10px] text-amber-300 mt-0.5">Tone changed — click Generate for new .WAV.</p>
                    </div>

                    <div class="sm:col-span-7">
                        <input id="directionInput" type="text" value="High-energy viral male Reels & Shorts host, punchy emphasis on hook words, brisk charismatic momentum" placeholder="Vocal direction (optional)..." class="w-full rounded-lg bg-slate-950/80 border border-slate-700 text-xs text-slate-100 placeholder-slate-500 px-2.5 py-1.5 outline-none focus:border-indigo-400">
                    </div>
                </div>
            </div>

            <!-- Script Editor, Pause Bar & Generate Actions -->
            <div class="bg-slate-900/90 border border-slate-800 rounded-xl p-3 sm:p-3.5 shadow-lg space-y-2">
                <div class="flex items-center justify-between gap-2">
                    <h2 class="text-[11px] font-bold uppercase tracking-wider text-indigo-400">2. Script &amp; Pauses</h2>
                    <div class="flex items-center gap-2 text-[11px] font-mono text-slate-400">
                        <span id="scriptWordCount">0 words</span>
                        <span>&middot;</span>
                        <span id="estReadTime">~0s</span>
                    </div>
                </div>

                <textarea id="scriptTextarea" rows="3" placeholder="Apna voiceover script yahan likhein ya paste karein..." class="w-full rounded-lg bg-slate-950/80 border border-slate-700/80 focus:border-indigo-400 outline-none p-2.5 text-xs sm:text-sm text-slate-100 placeholder-slate-500 leading-snug"></textarea>

                <div class="flex flex-wrap items-center justify-between gap-2">
                    <div class="flex items-center gap-1">
                        <button type="button" data-pause="0.3s" class="pause-insert-btn px-2 py-1 rounded-md text-[11px] font-mono bg-slate-800 hover:bg-slate-700 text-indigo-200 border border-slate-700 transition cursor-pointer">+0.3s</button>
                        <button type="button" data-pause="0.6s" class="pause-insert-btn px-2 py-1 rounded-md text-[11px] font-mono bg-slate-800 hover:bg-slate-700 text-indigo-200 border border-slate-700 transition cursor-pointer">+0.6s</button>
                        <button type="button" data-pause="1.0s" class="pause-insert-btn px-2 py-1 rounded-md text-[11px] font-mono bg-slate-800 hover:bg-slate-700 text-indigo-200 border border-slate-700 transition cursor-pointer">+1.0s</button>
                        <button id="clearScriptBtn" type="button" class="px-2 py-1 rounded-md text-[11px] font-semibold bg-slate-800/70 hover:bg-rose-950/60 text-slate-400 hover:text-rose-200 border border-slate-700/80 transition cursor-pointer">Clear</button>
                    </div>

                    <div class="flex items-center gap-1.5">
                        <button id="instantPreviewBtn" type="button" class="px-3 py-1.5 rounded-lg text-xs font-bold bg-slate-800 hover:bg-slate-700 text-indigo-200 border border-indigo-500/35 transition cursor-pointer">
                            Preview
                        </button>
                        <button id="generateAiBtn" type="button" class="px-4 py-1.5 rounded-lg text-xs font-extrabold bg-gradient-to-r from-indigo-500 via-purple-500 to-fuchsia-500 hover:from-indigo-400 hover:to-fuchsia-400 text-white shadow-md shadow-indigo-500/20 transition flex items-center gap-1.5 cursor-pointer">
                            <svg id="generateSpinner" class="hidden w-3.5 h-3.5 animate-spin" fill="none" viewBox="0 0 24 24">
                                <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                                <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8v4a4 4 0 00-4 4H4z"></path>
                            </svg>
                            <span id="generateBtnText">Generate .WAV</span>
                        </button>
                    </div>
                </div>
            </div>

            <!-- Compact Speed, Pitch & Takes Strip -->
            <div class="bg-slate-900/90 border border-slate-800 rounded-xl p-3 sm:p-3.5 shadow-lg space-y-2.5">
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <div>
                        <div class="flex justify-between text-[11px] mb-1">
                            <span class="text-slate-300 font-medium">Speed</span>
                            <span id="speedVal" class="font-mono text-indigo-300">1.12x</span>
                        </div>
                        <input id="speedSlider" type="range" min="0.70" max="1.45" step="0.02" value="1.12" class="w-full h-1.5 cursor-pointer">
                    </div>

                    <div>
                        <div class="flex justify-between text-[11px] mb-1">
                            <div class="flex items-center gap-2">
                                <span class="text-slate-300 font-medium">Pitch</span>
                                <button id="resetTuningBtn" type="button" class="text-[10px] text-slate-400 hover:text-white underline cursor-pointer">Reset</button>
                            </div>
                            <span id="pitchVal" class="font-mono text-indigo-300">0.95</span>
                        </div>
                        <input id="pitchSlider" type="range" min="0.65" max="1.65" step="0.03" value="0.95" class="w-full h-1.5 cursor-pointer">
                    </div>
                </div>

                <!-- Compact Takes History -->
                <div class="pt-2 border-t border-slate-800/80">
                    <div class="flex items-center justify-between mb-1.5">
                        <span class="text-[11px] font-bold uppercase tracking-wider text-slate-400">Takes</span>
                        <span id="historyCountLabel" class="text-[11px] font-mono text-slate-400">0 takes</span>
                    </div>
                    <div id="historyList" class="space-y-1.5 max-h-24 overflow-y-auto pr-1">
                        <p class="text-[11px] text-slate-500 py-1.5 text-center">Generated takes yahan aayengi.</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- Right Compact Monitor & Live Word Sync (5 Columns) -->
        <section class="lg:col-span-5">
            <div class="bg-slate-900/90 border border-slate-800 rounded-xl p-3 sm:p-3.5 shadow-lg space-y-3">
                <div class="flex items-center justify-between gap-2">
                    <h2 class="text-[11px] font-bold uppercase tracking-wider text-indigo-400">Monitor</h2>
                    <span id="audioSourcePill" class="text-[10px] font-mono px-2 py-0.5 rounded-full bg-slate-800 text-slate-400 border border-slate-700">
                        No Audio Yet
                    </span>
                </div>

                <div id="localFileNotice" class="hidden rounded-lg bg-amber-500/10 border border-amber-500/30 px-2.5 py-1.5 text-[10px] text-amber-200 leading-snug">
                    Local <span class="font-mono">file://</span> mode: AI .WAV ke liye <b>API Key</b> set karein, ya <b>Preview</b> se browser voice chalayein.
                </div>

                <!-- Compact Waveform Canvas -->
                <div class="relative rounded-xl overflow-hidden border border-slate-800 bg-slate-950 p-2">
                    <canvas id="waveformCanvas" class="w-full h-20 block"></canvas>
                    <div id="synthOverlay" class="hidden absolute inset-0 bg-slate-950/85 backdrop-blur-sm flex flex-col items-center justify-center text-center p-2">
                        <div class="w-6 h-6 rounded-full border-2 border-indigo-400 border-t-transparent animate-spin mb-1"></div>
                        <p class="text-[11px] font-bold text-white">Generating AI Voice...</p>
                    </div>
                </div>

                <!-- Transport & Scrubber -->
                <div class="space-y-2">
                    <div class="flex items-center justify-between text-[11px]">
                        <span id="activeTrackLabel" class="font-semibold text-slate-200 truncate max-w-[65%]">Ready to generate voiceover</span>
                        <span id="monitorTimeReadout" class="font-mono text-slate-400">00:00 / 00:00</span>
                    </div>

                    <input id="monitorScrubber" type="range" min="0" max="100" step="0.1" value="0" class="w-full h-1.5 cursor-pointer">

                    <div class="flex items-center justify-between gap-2">
                        <div class="flex items-center gap-1.5">
                            <button id="playPauseBtn" type="button" class="px-3.5 py-1.5 rounded-lg text-xs font-extrabold bg-indigo-500 hover:bg-indigo-400 text-white transition cursor-pointer">
                                Play
                            </button>
                            <button id="stopBtn" type="button" class="px-2.5 py-1.5 rounded-lg text-xs font-semibold bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-700 transition cursor-pointer">
                                Stop
                            </button>
                        </div>

                        <button id="speedCycleBtn" type="button" class="px-2.5 py-1.5 rounded-lg text-xs font-mono font-bold bg-slate-800 hover:bg-slate-700 text-indigo-300 border border-slate-700 transition cursor-pointer">
                            1.1x
                        </button>
                    </div>
                </div>

                <!-- Compact Word Sync Box -->
                <div class="border-t border-slate-800 pt-2.5 space-y-1.5">
                    <div class="flex items-center justify-between">
                        <span class="text-[10px] font-bold uppercase tracking-wider text-slate-400">Word Sync</span>
                        <span id="karaokeStatusTag" class="text-[10px] font-mono text-indigo-300">Idle</span>
                    </div>
                    <div id="karaokeWordBox" class="min-h-[76px] max-h-32 overflow-y-auto rounded-lg bg-slate-950/80 border border-slate-800/90 p-2 flex flex-wrap gap-1 content-start text-xs leading-relaxed">
                        <p class="text-[11px] text-slate-500">Script likhne par words yahan highlight honge.</p>
                    </div>
                </div>

                <audio id="voiceAudioPlayer" class="hidden" preload="auto"></audio>
            </div>
        </section>
    </main>

    <!-- Toast Notification Banner -->
    <div id="toastBanner" class="fixed bottom-5 right-5 z-50 hidden max-w-sm px-4 py-3 rounded-xl text-xs font-semibold shadow-2xl border transition-all"></div>

    <!-- Local API Key Modal (for file:// standalone usage in Chrome) -->
    <div id="apiKeyModal" class="hidden fixed inset-0 z-50 bg-slate-950/80 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="w-full max-w-md rounded-2xl bg-slate-900 border border-slate-700 p-4 space-y-3 shadow-2xl">
            <div class="flex items-center justify-between">
                <h3 class="text-sm font-bold text-white">Gemini API Key (Local Chrome Mode)</h3>
                <button id="closeApiModalBtn" type="button" class="text-xs text-slate-400 hover:text-white px-2 py-1 cursor-pointer">✕</button>
            </div>
            <p class="text-[11px] text-slate-400 leading-relaxed">
                Jab aap file download kar ke Chrome mein <span class="font-mono text-slate-300">file://</span> se chalate hain, to AI <span class="font-mono text-slate-300">.WAV</span> generation ke liye aapki apni Gemini API key is browser ke <span class="font-mono text-slate-300">localStorage</span> mein save hoti hai.
            </p>
            <input id="apiKeyInput" type="password" placeholder="AIzaSy..." autocomplete="off" class="w-full rounded-lg bg-slate-950 border border-slate-700 focus:border-indigo-400 outline-none px-3 py-2 text-xs font-mono text-slate-100">
            <div class="flex items-center justify-between gap-2 pt-1">
                <button id="clearApiKeyBtn" type="button" class="px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-800 hover:bg-rose-950/70 text-rose-300 border border-slate-700 transition cursor-pointer">
                    Clear Key
                </button>
                <div class="flex items-center gap-2">
                    <button id="cancelApiKeyBtn" type="button" class="px-3 py-1.5 rounded-lg text-xs font-semibold bg-slate-800 hover:bg-slate-700 text-slate-300 border border-slate-700 transition cursor-pointer">
                        Cancel
                    </button>
                    <button id="saveApiKeyBtn" type="button" class="px-3.5 py-1.5 rounded-lg text-xs font-bold bg-indigo-500 hover:bg-indigo-400 text-white transition cursor-pointer">
                        Save Key
                    </button>
                </div>
            </div>
        </div>
    </div>

    <script>
        // --- DOM Element References ---
        const apiKeyBtn = document.getElementById('apiKeyBtn');
        const apiKeyModal = document.getElementById('apiKeyModal');
        const closeApiModalBtn = document.getElementById('closeApiModalBtn');
        const cancelApiKeyBtn = document.getElementById('cancelApiKeyBtn');
        const saveApiKeyBtn = document.getElementById('saveApiKeyBtn');
        const clearApiKeyBtn = document.getElementById('clearApiKeyBtn');
        const apiKeyInput = document.getElementById('apiKeyInput');
        const localFileNotice = document.getElementById('localFileNotice');

        const loadInspiringBtn = document.getElementById('loadInspiringBtn');
        const loadViralHookBtn = document.getElementById('loadViralHookBtn');
        const downloadWavBtn = document.getElementById('downloadWavBtn');

        const selectedVoiceBadge = document.getElementById('selectedVoiceBadge');
        const toneSelect = document.getElementById('toneSelect');
        const toneChangeHint = document.getElementById('toneChangeHint');
        const directionInput = document.getElementById('directionInput');

        const scriptTextarea = document.getElementById('scriptTextarea');
        const scriptWordCount = document.getElementById('scriptWordCount');
        const estReadTime = document.getElementById('estReadTime');
        const clearScriptBtn = document.getElementById('clearScriptBtn');
        const instantPreviewBtn = document.getElementById('instantPreviewBtn');
        const generateAiBtn = document.getElementById('generateAiBtn');
        const generateSpinner = document.getElementById('generateSpinner');
        const generateBtnText = document.getElementById('generateBtnText');
        const resetTuningBtn = document.getElementById('resetTuningBtn');

        const speedSlider = document.getElementById('speedSlider');
        const pitchSlider = document.getElementById('pitchSlider');
        const speedVal = document.getElementById('speedVal');
        const pitchVal = document.getElementById('pitchVal');

        const historyList = document.getElementById('historyList');
        const historyCountLabel = document.getElementById('historyCountLabel');

        const audioSourcePill = document.getElementById('audioSourcePill');
        const waveformCanvas = document.getElementById('waveformCanvas');
        const wCtx = waveformCanvas.getContext('2d');
        const synthOverlay = document.getElementById('synthOverlay');

        const activeTrackLabel = document.getElementById('activeTrackLabel');
        const monitorTimeReadout = document.getElementById('monitorTimeReadout');
        const monitorScrubber = document.getElementById('monitorScrubber');
        const playPauseBtn = document.getElementById('playPauseBtn');
        const stopBtn = document.getElementById('stopBtn');
        const speedCycleBtn = document.getElementById('speedCycleBtn');

        const karaokeStatusTag = document.getElementById('karaokeStatusTag');
        const karaokeWordBox = document.getElementById('karaokeWordBox');
        const voiceAudioPlayer = document.getElementById('voiceAudioPlayer');
        const toastBanner = document.getElementById('toastBanner');

        // --- Studio State ---
        const VOICE_PROFILES = {
            Larry: {
                label: 'Larry (Reels Male)',
                gender: 'male',
                apiVoice: 'Orus',
                personaPrompt: 'Speak as Larry — a charismatic, high-energy male YouTube Shorts and Instagram Reels creator with punchy, fast-paced, hype social media host energy, crisp articulation, and strong hook emphasis.',
                defaultTone: 'High-Energy Viral Hook',
                defaultDirection: 'High-energy viral male Reels & Shorts host, punchy emphasis on hook words, brisk charismatic momentum',
                defaultSpeed: 1.12,
                defaultPitch: 0.95,
                semitoneShift: -0.5
            },
            'Aarav (Boy)': {
                label: 'Aarav (8yo Boy)',
                gender: 'boy',
                apiVoice: 'Puck',
                personaPrompt: 'Speak in the authentic voice of Aarav, an 8-year-old young boy — bright, curious, energetic kid boy timbre, youthful cadence, and playful wonder.',
                defaultTone: 'Friendly Conversational',
                defaultDirection: 'Sound like a bright, curious 8-year-old little boy with natural childlike excitement and higher youthful pitch',
                defaultSpeed: 1.04,
                defaultPitch: 1.38,
                semitoneShift: 4.5
            },
            'Anaya (Girl)': {
                label: 'Anaya (7yo Girl)',
                gender: 'girl',
                apiVoice: 'Leda',
                personaPrompt: 'Speak in the authentic voice of Anaya, a 7-year-old young girl — sweet, cheerful, expressive kid girl timbre, innocent enthusiasm, and light youthful cadence.',
                defaultTone: 'Friendly Conversational',
                defaultDirection: 'Sound like a sweet, cheerful 7-year-old little girl with innocent excitement and bright youthful pitch',
                defaultSpeed: 1.04,
                defaultPitch: 1.45,
                semitoneShift: 5.5
            },
            Kore: {
                label: 'Kore (Female)',
                gender: 'female',
                apiVoice: 'Kore',
                personaPrompt: 'Speak as Kore, a warm, heartfelt, emotional adult female storyteller.',
                defaultTone: 'Emotional & Inspiring',
                defaultDirection: 'Speak with heartfelt warmth and slight pauses for emotional impact',
                defaultSpeed: 1.0,
                defaultPitch: 1.02,
                semitoneShift: 0
            },
            Fenrir: {
                label: 'Fenrir (Deep Male)',
                gender: 'male',
                apiVoice: 'Fenrir',
                personaPrompt: 'Speak as Fenrir, a deep, dramatic, gripping adult male documentary narrator.',
                defaultTone: 'Dramatic & Suspenseful',
                defaultDirection: 'Deep, gripping documentary hook with crisp pauses before key reveals',
                defaultSpeed: 0.98,
                defaultPitch: 0.85,
                semitoneShift: -1.5
            },
            Puck: {
                label: 'Puck (Energetic Male)',
                gender: 'male',
                apiVoice: 'Puck',
                personaPrompt: 'Speak as Puck, an energetic, upbeat, punchy young adult male host.',
                defaultTone: 'High-Energy Viral Hook',
                defaultDirection: 'Energetic, punchy creator pacing with expressive emphasis',
                defaultSpeed: 1.06,
                defaultPitch: 1.02,
                semitoneShift: 0
            },
            Aoede: {
                label: 'Aoede (Clear Female)',
                gender: 'female',
                apiVoice: 'Aoede',
                personaPrompt: 'Speak as Aoede, a clear, engaging, bright adult female explainer voice.',
                defaultTone: 'Natural',
                defaultDirection: 'Clear, engaging, and friendly pacing for explainer clips',
                defaultSpeed: 1.0,
                defaultPitch: 1.05,
                semitoneShift: 0
            },
            Charon: {
                label: 'Charon (Calm Male)',
                gender: 'male',
                apiVoice: 'Charon',
                personaPrompt: 'Speak as Charon, a calm, serious, authoritative adult male commentary voice.',
                defaultTone: 'Calm Documentary',
                defaultDirection: 'Calm, grounded, and authoritative delivery',
                defaultSpeed: 0.96,
                defaultPitch: 0.82,
                semitoneShift: -2
            }
        };

        const INSPIRING_SAMPLE = "She may not live a normal life like everyone else, yet she never gave up. [pause 0.3s] Instead of begging or asking for handouts, she stands here working with her own hands to earn an honest living. Through long hours and fatigue, her dignity and dedication show us that hard work never goes to waste. True respect to her strength—she definitely deserves a like for this, so hit like and drop a kind word in the comments!";
        const VIRAL_HOOK_SAMPLE = "Stop scrolling! You will not believe what happened in just ten seconds. [pause 0.3s] Most people miss this one detail completely, and it changes everything. Watch till the end and drop a comment if you caught it!";

        const TONE_PRESETS = {
            'High-Energy Viral Hook': { rateMult: 1.08, pitchDelta: 0.04 },
            'Emotional & Inspiring': { rateMult: 0.92, pitchDelta: -0.02 },
            'Dramatic & Suspenseful': { rateMult: 0.88, pitchDelta: -0.08 },
            'Friendly Conversational': { rateMult: 1.0, pitchDelta: 0.05 },
            'Calm Documentary': { rateMult: 0.86, pitchDelta: -0.06 },
            'Natural': { rateMult: 1.0, pitchDelta: 0.0 }
        };

        let selectedVoice = 'Larry';
        let isGenerating = false;
        let isBrowserSpeaking = false;
        let currentTrack = null;
        let currentPeaks = [];
        let animFrameId = null;
        let wordTokens = [];
        let toastTimeout = null;
        let historyItems = [];
        let previewWatchdog = null;
        let fallbackPreviewTimer = null;
        let fallbackAudioCtx = null;

        const API_KEY_STORAGE_KEY = 'viral_voice_studio_gemini_key_v1';

        function getStoredApiKey() {
            try {
                return (localStorage.getItem(API_KEY_STORAGE_KEY) || '').trim();
            } catch (_) {
                return '';
            }
        }

        function setStoredApiKey(key) {
            try {
                const clean = (key || '').trim();
                if (clean) {
                    localStorage.setItem(API_KEY_STORAGE_KEY, clean);
                } else {
                    localStorage.removeItem(API_KEY_STORAGE_KEY);
                }
            } catch (_) {}
            refreshApiKeyUi();
        }

        function refreshApiKeyUi() {
            const hasKey = Boolean(getStoredApiKey());
            if (hasKey) {
                apiKeyBtn.textContent = 'API Key ✓';
                apiKeyBtn.className = 'px-2.5 py-1.5 rounded-lg text-[11px] font-semibold bg-emerald-500/15 hover:bg-emerald-500/25 text-emerald-300 border border-emerald-500/35 transition cursor-pointer';
            } else {
                apiKeyBtn.textContent = 'API Key';
                apiKeyBtn.className = 'px-2.5 py-1.5 rounded-lg text-[11px] font-semibold bg-slate-800 hover:bg-slate-700 text-amber-200 border border-slate-700 transition cursor-pointer';
            }
            if (window.location.protocol === 'file:') {
                localFileNotice.classList.toggle('hidden', hasKey);
            }
        }

        function openApiKeyModal() {
            apiKeyInput.value = getStoredApiKey();
            apiKeyModal.classList.remove('hidden');
            setTimeout(() => apiKeyInput.focus(), 40);
        }

        function closeApiKeyModal() {
            apiKeyModal.classList.add('hidden');
        }

        // --- Toast Notification ---
        function showToast(message, type = 'info') {
            toastBanner.textContent = message;
            toastBanner.classList.remove(
                'hidden',
                'bg-rose-950/95', 'border-rose-500/50', 'text-rose-200',
                'bg-emerald-950/95', 'border-emerald-500/50', 'text-emerald-200',
                'bg-slate-900/95', 'border-indigo-500/50', 'text-indigo-100'
            );

            if (type === 'error') {
                toastBanner.classList.add('bg-rose-950/95', 'border-rose-500/50', 'text-rose-200');
            } else if (type === 'success') {
                toastBanner.classList.add('bg-emerald-950/95', 'border-emerald-500/50', 'text-emerald-200');
            } else {
                toastBanner.classList.add('bg-slate-900/95', 'border-indigo-500/50', 'text-indigo-100');
            }

            clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => {
                toastBanner.classList.add('hidden');
            }, 3400);
        }

        // --- Time & Script Stats ---
        function formatClock(sec) {
            const s = Math.max(0, Number(sec) || 0);
            const mins = Math.floor(s / 60);
            const rem = Math.floor(s % 60);
            return `${String(mins).padStart(2, '0')}:${String(rem).padStart(2, '0')}`;
        }

        function parseScriptWords(text) {
            const clean = text.replace(/\[pause\s*[\d.]+s?\]/gi, ' ').trim();
            if (!clean) return [];
            return clean.split(/\s+/).filter(Boolean);
        }

        function rebuildKaraokeTokens() {
            const words = parseScriptWords(scriptTextarea.value);
            wordTokens = words;
            if (words.length === 0) {
                karaokeWordBox.innerHTML = '<p class="text-xs text-slate-500">Script likhne par words yahan live highlight honge.</p>';
                return;
            }
            karaokeWordBox.innerHTML = words.map((w, idx) =>
                `<span data-widx="${idx}" class="k-word px-1.5 py-0.5 rounded-md border border-transparent text-slate-300 transition-all duration-100">${escapeHtml(w)}</span>`
            ).join('');
        }

        function highlightWordAtIndex(activeIdx) {
            const spans = karaokeWordBox.querySelectorAll('.k-word');
            spans.forEach((span, idx) => {
                if (activeIdx >= 0 && idx === activeIdx) {
                    span.className = 'k-word px-1.5 py-0.5 rounded-md border karaoke-active font-bold transition-all duration-100';
                } else if (activeIdx >= 0 && idx < activeIdx) {
                    span.className = 'k-word px-1.5 py-0.5 rounded-md border border-transparent text-slate-400 transition-all duration-100';
                } else {
                    span.className = 'k-word px-1.5 py-0.5 rounded-md border border-transparent text-slate-300 transition-all duration-100';
                }
            });
        }

        function updateScriptStats() {
            const words = parseScriptWords(scriptTextarea.value);
            const rate = parseFloat(speedSlider.value) || 1.0;
            const estSec = Math.max(1, Math.round((words.length / (2.4 * rate))));
            scriptWordCount.textContent = `${words.length} ${words.length === 1 ? 'word' : 'words'}`;
            estReadTime.textContent = `~${estSec}s read`;
            rebuildKaraokeTokens();
        }

        function escapeHtml(str) {
            return String(str)
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;');
        }

        // --- Base64 & WAV Encoding Helpers ---
        function base64ToUint8Array(base64) {
            const binary = atob(base64);
            const len = binary.length;
            const bytes = new Uint8Array(len);
            for (let i = 0; i < len; i++) {
                bytes[i] = binary.charCodeAt(i);
            }
            return bytes;
        }

        function pcm16ToWavBlob(pcmBytes, sampleRate = 24000, numChannels = 1) {
            const byteRate = sampleRate * numChannels * 2;
            const blockAlign = numChannels * 2;
            const dataSize = pcmBytes.byteLength;
            const buffer = new ArrayBuffer(44 + dataSize);
            const view = new DataView(buffer);

            const writeStr = (offset, str) => {
                for (let i = 0; i < str.length; i++) {
                    view.setUint8(offset + i, str.charCodeAt(i));
                }
            };

            writeStr(0, 'RIFF');
            view.setUint32(4, 36 + dataSize, true);
            writeStr(8, 'WAVE');
            writeStr(12, 'fmt ');
            view.setUint32(16, 16, true);
            view.setUint16(20, 1, true); // PCM
            view.setUint16(22, numChannels, true);
            view.setUint32(24, sampleRate, true);
            view.setUint32(28, byteRate, true);
            view.setUint16(32, blockAlign, true);
            view.setUint16(34, 16, true); // 16-bit
            writeStr(36, 'data');
            view.setUint32(40, dataSize, true);

            new Uint8Array(buffer, 44).set(pcmBytes);
            return new Blob([buffer], { type: 'audio/wav' });
        }

        function computePeaksFromPcm16(pcmBytes, bars = 72) {
            const sampleCount = Math.floor(pcmBytes.byteLength / 2);
            if (sampleCount <= 0) return Array(bars).fill(0.15);
            const view = new DataView(pcmBytes.buffer, pcmBytes.byteOffset, pcmBytes.byteLength);
            const step = Math.max(1, Math.floor(sampleCount / bars));
            const peaks = [];

            for (let b = 0; b < bars; b++) {
                const start = b * step;
                const end = Math.min(sampleCount, start + step);
                let maxAmp = 0;
                for (let i = start; i < end; i += 2) {
                    const val = Math.abs(view.getInt16(i * 2, true)) / 32768;
                    if (val > maxAmp) maxAmp = val;
                }
                peaks.push(Math.max(0.08, Math.min(1, maxAmp)));
            }
            return peaks;
        }

        // Resample PCM16 buffer by semitone shift so child/deep personas keep distinct vocal timbre in WAV export
        function pitchShiftPcm16(pcmBytes, semitones) {
            if (!semitones || Math.abs(semitones) < 0.1) return pcmBytes;
            const factor = Math.pow(2, semitones / 12);
            const inView = new DataView(pcmBytes.buffer, pcmBytes.byteOffset, pcmBytes.byteLength);
            const inSamples = Math.floor(pcmBytes.byteLength / 2);
            const outSamples = Math.max(1, Math.floor(inSamples / factor));
            const outBuffer = new ArrayBuffer(outSamples * 2);
            const outView = new DataView(outBuffer);

            for (let i = 0; i < outSamples; i++) {
                const srcPos = i * factor;
                const idx0 = Math.floor(srcPos);
                const idx1 = Math.min(inSamples - 1, idx0 + 1);
                const frac = srcPos - idx0;
                const s0 = inView.getInt16(idx0 * 2, true);
                const s1 = inView.getInt16(idx1 * 2, true);
                const interp = Math.round(s0 + (s1 - s0) * frac);
                outView.setInt16(i * 2, Math.max(-32768, Math.min(32767, interp)), true);
            }
            return new Uint8Array(outBuffer);
        }

        // --- Waveform Canvas Renderer ---
        function syncWaveformCanvas() {
            const rect = waveformCanvas.getBoundingClientRect();
            const dpr = Math.min(2, window.devicePixelRatio || 1);
            const w = Math.max(240, Math.floor(rect.width * dpr));
            const h = Math.max(96, Math.floor(rect.height * dpr));
            if (waveformCanvas.width !== w || waveformCanvas.height !== h) {
                waveformCanvas.width = w;
                waveformCanvas.height = h;
            }
            drawWaveform();
        }

        function drawWaveform(progress = 0) {
            const w = waveformCanvas.width;
            const h = waveformCanvas.height;
            wCtx.clearRect(0, 0, w, h);

            const bars = currentPeaks.length > 0 ? currentPeaks : Array.from({ length: 64 }, (_, i) =>
                0.16 + 0.14 * Math.abs(Math.sin(i * 0.35))
            );

            const gap = Math.max(2, Math.floor(w / (bars.length * 4)));
            const barW = Math.max(2, Math.floor((w - gap * (bars.length - 1)) / bars.length));
            const totalSpan = bars.length * (barW + gap) - gap;
            const startX = Math.max(0, Math.floor((w - totalSpan) / 2));
            const midY = Math.floor(h / 2);
            const maxBarH = Math.floor(h * 0.78);

            for (let i = 0; i < bars.length; i++) {
                const x = startX + i * (barW + gap);
                const barRatio = (i + 1) / bars.length;
                const isPlayed = barRatio <= progress;
                const amp = Math.max(0.1, bars[i]);
                const bh = Math.max(6, Math.round(amp * maxBarH));
                const y = midY - Math.round(bh / 2);

                if (isPlayed) {
                    const grad = wCtx.createLinearGradient(0, y, 0, y + bh);
                    grad.addColorStop(0, '#818cf8');
                    grad.addColorStop(1, '#e879f9');
                    wCtx.fillStyle = grad;
                } else {
                    wCtx.fillStyle = 'rgba(100, 116, 139, 0.35)';
                }

                wCtx.beginPath();
                wCtx.roundRect ? wCtx.roundRect(x, y, barW, bh, 999) : wCtx.rect(x, y, barW, bh);
                wCtx.fill();
            }
        }

        // --- Prompt Builder with Pause Markers ---
        function buildTtsPrompt(rawScript, tone, direction) {
            const profile = VOICE_PROFILES[selectedVoice] || VOICE_PROFILES.Larry;
            const formattedScript = rawScript.replace(/\[pause\s*([\d.]+)s?\]/gi, (_, sec) => {
                const val = parseFloat(sec) || 0.5;
                return ` ... (${val} second pause) ... `;
            });

            const styleNotes = [profile.personaPrompt];
            if (tone && tone !== 'Natural') styleNotes.push(`Tone: ${tone}.`);
            if (direction && direction.trim()) styleNotes.push(`Delivery: ${direction.trim()}.`);

            return `${styleNotes.join(' ')}\n\nRead the following script clearly and naturally:\n"${formattedScript.trim()}"`;
        }

        // --- Exponential Backoff Fetch Helper ---
        async function fetchWithRetry(url, options, maxRetries = 4) {
            let delay = 800;
            for (let attempt = 0; attempt <= maxRetries; attempt++) {
                try {
                    const res = await fetch(url, options);
                    if (res.ok) return res;
                    if (res.status !== 429 && res.status < 500) {
                        const errBody = await res.text();
                        throw new Error(`API Error (${res.status}): ${errBody}`);
                    }
                } catch (err) {
                    if (attempt === maxRetries) throw err;
                }
                await new Promise(r => setTimeout(r, delay));
                delay *= 2;
            }
            throw new Error('TTS request failed after retries');
        }

        // --- Stop All Playback cleanly ---
        function stopAllPlayback() {
            if (previewWatchdog) {
                clearTimeout(previewWatchdog);
                previewWatchdog = null;
            }
            if (fallbackPreviewTimer) {
                clearInterval(fallbackPreviewTimer);
                fallbackPreviewTimer = null;
            }
            voiceAudioPlayer.pause();
            if ('speechSynthesis' in window) {
                try {
                    window.speechSynthesis.cancel();
                } catch (_) {}
            }
            isBrowserSpeaking = false;
            if (animFrameId) {
                cancelAnimationFrame(animFrameId);
                animFrameId = null;
            }
            playPauseBtn.textContent = 'Play';
            karaokeStatusTag.textContent = 'Idle';
            highlightWordAtIndex(-1);
        }
        // --- Instant Browser Web Speech Preview (with Mobile WebView Fallback) ---
        function runSilentVisualPreview(activeVoiceName) {
            const profile = VOICE_PROFILES[activeVoiceName] || VOICE_PROFILES.Larry;
            const totalWords = Math.max(1, wordTokens.length);
            const speedValNum = parseFloat(speedSlider.value) || 1.0;
            const approxDur = Math.max(2.0, totalWords / (2.4 * speedValNum));
            const startPerf = performance.now();

            isBrowserSpeaking = true;
            playPauseBtn.textContent = 'Pause';
            audioSourcePill.textContent = `Visual Sync: ${activeVoiceName}`;
            audioSourcePill.className = 'text-[11px] font-mono px-2.5 py-1 rounded-full bg-amber-500/15 text-amber-300 border border-amber-500/30';
            activeTrackLabel.textContent = `WebView Sync Preview • ${profile.label}`;
            karaokeStatusTag.textContent = 'Syncing Words...';

            const finishVisual = () => {
                if (fallbackPreviewTimer) {
                    clearInterval(fallbackPreviewTimer);
                    fallbackPreviewTimer = null;
                }
                isBrowserSpeaking = false;
                playPauseBtn.textContent = 'Play';
                karaokeStatusTag.textContent = 'Idle';
                drawWaveform(0);
                highlightWordAtIndex(-1);
            };

            fallbackPreviewTimer = setInterval(() => {
                if (!isBrowserSpeaking) {
                    finishVisual();
                    return;
                }
                const elapsed = (performance.now() - startPerf) / 1000;
                const ratio = Math.min(1, elapsed / approxDur);
                monitorScrubber.value = (ratio * 100).toFixed(2);
                monitorTimeReadout.textContent = `${formatClock(elapsed)} / ~${formatClock(approxDur)}`;
                drawWaveform(ratio);
                const wIdx = Math.min(totalWords - 1, Math.floor(ratio * totalWords));
                highlightWordAtIndex(wIdx);

                if (elapsed >= approxDur) {
                    finishVisual();
                }
            }, 90);
        }

        // --- Generate Real AI Voiceover (.WAV) via Gemini TTS ---
        async function generateAiVoiceover() {
            const rawScript = scriptTextarea.value.trim();
            if (!rawScript) {
                showToast('Pehle script likhein!', 'error');
                return;
            }
            if (isGenerating) return;

            stopAllPlayback();
            isGenerating = true;
            generateAiBtn.disabled = true;
            generateSpinner.classList.remove('hidden');
            generateBtnText.textContent = `Generating ${selectedVoice}...`;
            synthOverlay.classList.remove('hidden');

            const activeVoiceName = selectedVoice;
            const tone = toneSelect.value;
            const direction = directionInput.value;
            const promptText = buildTtsPrompt(rawScript, tone, direction);
            const profile = VOICE_PROFILES[activeVoiceName] || VOICE_PROFILES.Larry;

            const apiKey = getStoredApiKey();
            if (!apiKey && window.location.protocol === 'file:') {
                isGenerating = false;
                generateAiBtn.disabled = false;
                generateSpinner.classList.add('hidden');
                generateBtnText.textContent = 'Generate .WAV';
                synthOverlay.classList.add('hidden');
                showToast('Local file:// mode mein AI .WAV ke liye pehle API Key save karein (ya Preview dabayein).', 'info');
                openApiKeyModal();
                return;
            }

            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-tts:generateContent?key=${encodeURIComponent(apiKey)}`;
            const payload = {
                contents: [{
                    role: 'user',
                    parts: [{ text: promptText }]
                }],
                generationConfig: {
                    responseModalities: ['AUDIO'],
                    speechConfig: {
                        voiceConfig: {
                            prebuiltVoiceConfig: {
                                voiceName: profile.apiVoice
                            }
                        }
                    }
                }
            };

            try {
                const response = await fetchWithRetry(apiUrl, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(payload)
                });

                const result = await response.json();
                const inlineData = result?.candidates?.[0]?.content?.parts?.[0]?.inlineData;
                if (!inlineData || !inlineData.data) {
                    throw new Error('No audio payload returned from TTS model');
                }

                let sampleRate = 24000;
                const mimeMatch = String(inlineData.mimeType || '').match(/rate=(\d+)/i);
                if (mimeMatch) {
                    sampleRate = parseInt(mimeMatch[1], 10) || 24000;
                }

                const rawPcmBytes = base64ToUint8Array(inlineData.data);
                const tunedPcmBytes = pitchShiftPcm16(rawPcmBytes, profile.semitoneShift || 0);
                const wavBlob = pcm16ToWavBlob(tunedPcmBytes, sampleRate, 1);
                const peaks = computePeaksFromPcm16(tunedPcmBytes, 72);

                const timestamp = new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' });
                const safeVoiceSlug = activeVoiceName.toLowerCase().replace(/[^a-z0-9]+/g, '_').replace(/^_|_$/g, '');
                const filename = `${safeVoiceSlug}_voiceover_${Date.now()}.wav`;
                const wavUrl = URL.createObjectURL(wavBlob);

                const entry = {
                    id: Date.now(),
                    voice: activeVoiceName,
                    tone,
                    snippet: rawScript.slice(0, 85) + (rawScript.length > 85 ? '...' : ''),
                    url: wavUrl,
                    filename,
                    peaks,
                    time: timestamp
                };

                historyItems.unshift(entry);
                renderHistoryList();
                toneChangeHint.classList.add('hidden');
                loadAudioTrack(entry, true);
                showToast(`AI Voiceover (${profile.label}) tayyar hai!`, 'success');
            } catch (err) {
                console.warn('AI TTS fallback to Instant Browser Voice:', err);
                showToast(`AI cloud TTS abhi available nahi hai—${profile.label} Browser Preview chala rahe hain.`, 'info');
                runBrowserSpeechPreview();
            } finally {
                isGenerating = false;
                generateAiBtn.disabled = false;
                generateSpinner.classList.add('hidden');
                generateBtnText.textContent = 'Generate .WAV';
                synthOverlay.classList.add('hidden');
            }
        }

        // --- Load Generated Track into Studio Monitor ---
        function loadAudioTrack(entry, autoPlay = false) {
            stopAllPlayback();
            currentTrack = entry;
            currentPeaks = entry.peaks || [];
            voiceAudioPlayer.src = entry.url;
            voiceAudioPlayer.playbackRate = parseFloat(speedSlider.value) || 1.0;

            activeTrackLabel.textContent = `${entry.voice} • ${entry.tone}`;
            audioSourcePill.textContent = 'AI .WAV Ready';
            audioSourcePill.className = 'text-[11px] font-mono px-2.5 py-1 rounded-full bg-emerald-500/15 text-emerald-300 border border-emerald-500/30';
            downloadWavBtn.disabled = false;
            monitorScrubber.value = 0;
            drawWaveform(0);

            if (autoPlay) {
                playGeneratedTrack();
            }
        }

        async function playGeneratedTrack() {
            if (!currentTrack || !voiceAudioPlayer.src) return;
            try {
                voiceAudioPlayer.playbackRate = parseFloat(speedSlider.value) || 1.0;
                await voiceAudioPlayer.play();
                playPauseBtn.textContent = 'Pause';
                karaokeStatusTag.textContent = 'Playing AI Audio';
                startAudioMonitorLoop();
            } catch (err) {
                console.warn('Audio playback error:', err);
                showToast('Audio play nahi ho saka. Dobara Play dabayein.', 'error');
            }
        }

        function startAudioMonitorLoop() {
            cancelAnimationFrame(animFrameId);
            const step = () => {
                if (voiceAudioPlayer.paused || voiceAudioPlayer.ended) {
                    playPauseBtn.textContent = 'Play';
                    karaokeStatusTag.textContent = 'Idle';
                    return;
                }
                const dur = voiceAudioPlayer.duration || 1;
                const cur = voiceAudioPlayer.currentTime || 0;
                const ratio = Math.max(0, Math.min(1, cur / dur));

                monitorScrubber.value = (ratio * 100).toFixed(2);
                monitorTimeReadout.textContent = `${formatClock(cur)} / ${formatClock(dur)}`;
                drawWaveform(ratio);

                if (wordTokens.length > 0) {
                    const idx = Math.min(wordTokens.length - 1, Math.floor(ratio * wordTokens.length));
                    highlightWordAtIndex(idx);
                }

                animFrameId = requestAnimationFrame(step);
            };
            animFrameId = requestAnimationFrame(step);
        }

        // --- Smart System Voice Matcher for Instant Browser Preview ---
        function pickBestSystemVoice(voices, voiceName) {
            if (!voices || voices.length === 0) return null;
            const profile = VOICE_PROFILES[voiceName] || VOICE_PROFILES.Larry;
            const enVoices = voices.filter(v => v.lang && v.lang.toLowerCase().startsWith('en'));
            const pool = enVoices.length > 0 ? enVoices : voices;

            const maleKeywords = ['david', 'mark', 'guy', 'daniel', 'james', 'george', 'alex', 'fred', 'tom', 'oliver', 'ryan', 'william', 'liam', 'rishi', 'prabhat', 'male', 'man'];
            const femaleKeywords = ['zira', 'aria', 'jenny', 'samantha', 'victoria', 'karen', 'moira', 'tessa', 'susan', 'hazel', 'emma', 'ava', 'heera', 'neerja', 'female', 'woman'];

            const isMaleVoice = (v) => maleKeywords.some(k => v.name.toLowerCase().includes(k));
            const isFemaleVoice = (v) => femaleKeywords.some(k => v.name.toLowerCase().includes(k));

            let malePool = pool.filter(isMaleVoice);
            let femalePool = pool.filter(isFemaleVoice);

            // Fallback across all installed voices if English-only pool had fewer options
            if (malePool.length === 0) malePool = voices.filter(isMaleVoice);
            if (femalePool.length === 0) femalePool = voices.filter(isFemaleVoice);

            const personaOrder = ['Larry', 'Aarav (Boy)', 'Anaya (Girl)', 'Kore', 'Fenrir', 'Puck', 'Aoede', 'Charon'];
            const personaSlot = Math.max(0, personaOrder.indexOf(voiceName));

            if (profile.gender === 'male') {
                if (malePool.length > 0) {
                    const idxMap = { Larry: 0, Fenrir: 1, Puck: 2, Charon: 3 };
                    return malePool[(idxMap[voiceName] ?? 0) % malePool.length];
                }
            } else if (profile.gender === 'female') {
                if (femalePool.length > 0) {
                    const idxMap = { Kore: 0, Aoede: 1 };
                    return femalePool[(idxMap[voiceName] ?? 0) % femalePool.length];
                }
            } else if (profile.gender === 'boy' || profile.gender === 'girl') {
                if (femalePool.length > 0) {
                    return femalePool[(voiceName === 'Anaya (Girl)' ? 1 : 0) % femalePool.length];
                }
            }

            return pool[personaSlot % pool.length];
        }

        function getPreviewProsody(voiceName, voices) {
            const profile = VOICE_PROFILES[voiceName] || VOICE_PROFILES.Larry;
            const enCount = (voices || []).filter(v => v.lang && v.lang.toLowerCase().startsWith('en')).length;
            const hasDiverseVoices = enCount >= 3 || (voices && voices.length >= 4);

            const sliderSpeed = parseFloat(speedSlider.value);
            const sliderPitch = parseFloat(pitchSlider.value);
            const toneCfg = TONE_PRESETS[toneSelect.value] || TONE_PRESETS.Natural;

            // Apply selected Delivery Tone shaping on top of persona/slider settings for Instant Preview
            const baseRate = Number.isFinite(sliderSpeed) ? sliderSpeed : profile.defaultSpeed;
            const basePitch = Number.isFinite(sliderPitch) ? sliderPitch : profile.defaultPitch;
            const rate = Math.max(0.65, Math.min(1.65, Number((baseRate * toneCfg.rateMult).toFixed(2))));
            let pitch = Math.max(0.55, Math.min(1.85, Number((basePitch + toneCfg.pitchDelta).toFixed(2))));

            if (!hasDiverseVoices && Math.abs(basePitch - profile.defaultPitch) < 0.02) {
                const fallbackPitchMap = {
                    'Larry': 0.90,
                    'Aarav (Boy)': 1.48,
                    'Anaya (Girl)': 1.60,
                    'Kore': 1.12,
                    'Fenrir': 0.72,
                    'Puck': 1.05,
                    'Aoede': 1.24,
                    'Charon': 0.65
                };
                const personaFallback = fallbackPitchMap[voiceName] ?? basePitch;
                pitch = Math.max(0.55, Math.min(1.85, Number((personaFallback + toneCfg.pitchDelta).toFixed(2))));
            }

            return { rate, pitch };
        }

        // --- Instant Browser Web Speech Preview ---
        function runBrowserSpeechPreview() {
            const rawScript = scriptTextarea.value.trim();
            if (!rawScript) {
                showToast('Pehle script likhein!', 'error');
                return;
            }
            const hasSpeechApi = ('speechSynthesis' in window) && (typeof window.SpeechSynthesisUtterance !== 'undefined');
            if (!hasSpeechApi) {
                stopAllPlayback();
                runSilentVisualPreview(selectedVoice);
                showToast('Is mobile WebView mein system voice API nahi hai—Word Sync preview chalaya gaya hai. Real voice ke liye API Key se .WAV generate karein.', 'info');
                return;
            }

            stopAllPlayback();
            const activeVoiceAtStart = selectedVoice;
            const profile = VOICE_PROFILES[activeVoiceAtStart] || VOICE_PROFILES.Larry;
            const spokenText = rawScript.replace(/\[pause\s*[\d.]+s?\]/gi, ', ');
            const utterance = new SpeechSynthesisUtterance(spokenText);

            const voices = window.speechSynthesis.getVoices();
            const matchedVoice = pickBestSystemVoice(voices, activeVoiceAtStart);
            const prosody = getPreviewProsody(activeVoiceAtStart, voices);

            utterance.rate = prosody.rate;
            utterance.pitch = prosody.pitch;
            if (matchedVoice) {
                utterance.voice = matchedVoice;
                utterance.lang = matchedVoice.lang || 'en-US';
            } else {
                utterance.lang = 'en-US';
            }

            isBrowserSpeaking = true;
            playPauseBtn.textContent = 'Pause';
            audioSourcePill.textContent = `Preview: ${activeVoiceAtStart}`;
            audioSourcePill.className = 'text-[11px] font-mono px-2.5 py-1 rounded-full bg-indigo-500/15 text-indigo-300 border border-indigo-500/30';
            activeTrackLabel.textContent = `Browser Preview • ${profile.label}${matchedVoice ? ` (${matchedVoice.name})` : ''}`;
            karaokeStatusTag.textContent = `Speaking (${activeVoiceAtStart})`;

            const totalWords = Math.max(1, wordTokens.length);
            const approxDur = Math.max(1.5, totalWords / (2.4 * prosody.rate));
            const startPerf = performance.now();

            utterance.onboundary = (ev) => {
                if (ev.name === 'word') {
                    const charIdx = Math.max(0, ev.charIndex || 0);
                    const spokenPrefix = spokenText.slice(0, charIdx).replace(/\[pause\s*[\d.]+s?\]/gi, ' ').trim();
                    const wordIdx = spokenPrefix ? spokenPrefix.split(/\s+/).length : 0;
                    highlightWordAtIndex(Math.min(totalWords - 1, wordIdx));
                }
            };

            const finishSpeech = () => {
                if (previewWatchdog) {
                    clearTimeout(previewWatchdog);
                    previewWatchdog = null;
                }
                isBrowserSpeaking = false;
                playPauseBtn.textContent = 'Play';
                karaokeStatusTag.textContent = 'Idle';
                drawWaveform(0);
                highlightWordAtIndex(-1);
                if (animFrameId) {
                    cancelAnimationFrame(animFrameId);
                    animFrameId = null;
                }
            };

            utterance.onend = finishSpeech;
            utterance.onerror = finishSpeech;

            const tickPreview = () => {
                if (!isBrowserSpeaking) return;
                const elapsed = (performance.now() - startPerf) / 1000;
                const ratio = Math.min(1, elapsed / approxDur);
                monitorScrubber.value = (ratio * 100).toFixed(2);
                monitorTimeReadout.textContent = `${formatClock(elapsed)} / ~${formatClock(approxDur)}`;
                drawWaveform(ratio);
                if (!utterance.onboundary) {
                    const wIdx = Math.min(totalWords - 1, Math.floor(ratio * totalWords));
                    highlightWordAtIndex(wIdx);
                }
                if (elapsed >= approxDur + 2.5) {
                    finishSpeech();
                    return;
                }
                animFrameId = requestAnimationFrame(tickPreview);
            };

            animFrameId = requestAnimationFrame(tickPreview);
            try {
                // Chrome sometimes leaves speechSynthesis paused or stuck after file:// reload
                if (window.speechSynthesis.paused) {
                    window.speechSynthesis.resume();
                }
                window.speechSynthesis.speak(utterance);
                previewWatchdog = setTimeout(() => {
                    if (isBrowserSpeaking && !window.speechSynthesis.speaking) {
                        finishSpeech();
                        showToast('Chrome mein browser voice start nahi hui—system TTS check karein ya API Key se AI .WAV generate karein.', 'error');
                    }
                }, 1400);
            } catch (err) {
                console.warn('SpeechSynthesis error:', err);
                runSilentVisualPreview(activeVoiceAtStart);
                showToast('Mobile voice API block thi—Word Sync preview chalaya gaya hai.', 'info');
            }
        }

        // --- History Rendering ---
        function renderHistoryList() {
            historyCountLabel.textContent = `${historyItems.length} ${historyItems.length === 1 ? 'take' : 'takes'}`;
            if (historyItems.length === 0) {
                historyList.innerHTML = '<p class="text-xs text-slate-500 py-5 text-center">Jab aap AI Voiceover generate karenge to yahan takes save hongi.</p>';
                return;
            }

            historyList.innerHTML = historyItems.map((item, idx) => `
                <div class="flex items-center justify-between gap-2.5 p-2.5 rounded-xl bg-slate-950/75 border border-slate-800 hover:border-slate-700 transition">
                    <div class="min-w-0 flex-1">
                        <div class="text-[11px] font-mono text-indigo-300">
                            ${escapeHtml(item.voice)} &middot; ${escapeHtml(item.tone)} &middot; ${escapeHtml(item.time)}
                        </div>
                        <div class="text-xs font-medium text-slate-200 truncate">${escapeHtml(item.snippet)}</div>
                    </div>
                    <div class="flex items-center gap-1.5 shrink-0">
                        <button type="button" data-hidx="${idx}" class="h-play-btn px-2.5 py-1.5 rounded-lg text-xs font-bold bg-indigo-500/20 hover:bg-indigo-500 text-indigo-200 hover:text-white border border-indigo-500/30 transition cursor-pointer">
                            Play
                        </button>
                        <a href="${item.url}" download="${item.filename}" class="px-2.5 py-1.5 rounded-lg text-xs font-bold bg-emerald-500/20 hover:bg-emerald-500 text-emerald-200 hover:text-slate-950 border border-emerald-500/30 transition">
                            WAV
                        </a>
                    </div>
                </div>
            `).join('');

            document.querySelectorAll('.h-play-btn').forEach(btn => {
                btn.addEventListener('click', (e) => {
                    const idx = Number(e.currentTarget.dataset.hidx);
                    if (historyItems[idx]) {
                        loadAudioTrack(historyItems[idx], true);
                    }
                });
            });
        }

        // --- Voice Selection UI ---
        function selectVoicePersona(voiceName, applyDefaults = true) {
            stopAllPlayback();
            selectedVoice = voiceName;
            const profile = VOICE_PROFILES[voiceName];
            selectedVoiceBadge.textContent = `Voice: ${profile ? profile.label : voiceName}`;
            document.querySelectorAll('.voice-card').forEach(card => {
                const isSelected = card.dataset.voice === voiceName;
                card.className = isSelected
                    ? 'voice-card text-left p-3 rounded-xl border border-indigo-400 bg-indigo-500/15 transition cursor-pointer'
                    : 'voice-card text-left p-3 rounded-xl border border-slate-800 bg-slate-950/70 hover:border-slate-600 transition cursor-pointer';
            });

            if (applyDefaults && profile) {
                toneSelect.value = profile.defaultTone;
                toneChangeHint.classList.add('hidden');
                directionInput.value = profile.defaultDirection;
                speedSlider.value = profile.defaultSpeed.toFixed(2);
                speedVal.textContent = `${profile.defaultSpeed.toFixed(2)}x`;
                speedCycleBtn.textContent = `${profile.defaultSpeed.toFixed(1)}x`;
                pitchSlider.value = profile.defaultPitch.toFixed(2);
                pitchVal.textContent = profile.defaultPitch.toFixed(2);
                updateScriptStats();
            }
        }

        // --- Event Listeners ---
        apiKeyBtn.addEventListener('click', openApiKeyModal);
        closeApiModalBtn.addEventListener('click', closeApiKeyModal);
        cancelApiKeyBtn.addEventListener('click', closeApiKeyModal);
        saveApiKeyBtn.addEventListener('click', () => {
            setStoredApiKey(apiKeyInput.value);
            closeApiKeyModal();
            showToast(getStoredApiKey() ? 'Gemini API Key save ho gayi!' : 'API Key clear kar di gayi.', 'success');
        });
        clearApiKeyBtn.addEventListener('click', () => {
            apiKeyInput.value = '';
            setStoredApiKey('');
            showToast('API Key remove kar di gayi.', 'info');
        });
        apiKeyModal.addEventListener('click', (e) => {
            if (e.target === apiKeyModal) closeApiKeyModal();
        });

        document.querySelectorAll('.voice-card').forEach(card => {
            card.addEventListener('click', () => {
                selectVoicePersona(card.dataset.voice, true);
            });
        });

        toneSelect.addEventListener('change', () => {
            const chosenTone = toneSelect.value;
            if (currentTrack && currentTrack.tone !== chosenTone) {
                toneChangeHint.classList.remove('hidden');
                audioSourcePill.textContent = 'Tone Changed';
                audioSourcePill.className = 'text-[11px] font-mono px-2.5 py-1 rounded-full bg-amber-500/15 text-amber-300 border border-amber-500/30';
            } else {
                toneChangeHint.classList.add('hidden');
            }
            showToast(`Tone "${chosenTone}" set ho gaya — Instant Preview mein apply hoga aur naye .WAV ke liye Generate dabayein.`, 'info');
        });

        document.querySelectorAll('.pause-insert-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                const dur = btn.dataset.pause;
                const tag = ` [pause ${dur}] `;
                const start = scriptTextarea.selectionStart ?? scriptTextarea.value.length;
                const end = scriptTextarea.selectionEnd ?? scriptTextarea.value.length;
                const before = scriptTextarea.value.slice(0, start);
                const after = scriptTextarea.value.slice(end);
                scriptTextarea.value = before + tag + after;
                scriptTextarea.focus();
                const caret = start + tag.length;
                scriptTextarea.setSelectionRange(caret, caret);
                updateScriptStats();
            });
        });

        clearScriptBtn.addEventListener('click', () => {
            stopAllPlayback();
            scriptTextarea.value = '';
            updateScriptStats();
        });

        loadInspiringBtn.addEventListener('click', () => {
            selectVoicePersona('Kore', true);
            scriptTextarea.value = INSPIRING_SAMPLE;
            updateScriptStats();
        });

        loadViralHookBtn.addEventListener('click', () => {
            selectVoicePersona('Larry', true);
            scriptTextarea.value = VIRAL_HOOK_SAMPLE;
            updateScriptStats();
        });

        scriptTextarea.addEventListener('input', updateScriptStats);

        speedSlider.addEventListener('input', () => {
            const val = parseFloat(speedSlider.value) || 1.0;
            speedVal.textContent = `${val.toFixed(2)}x`;
            speedCycleBtn.textContent = `${val.toFixed(1)}x`;
            if (voiceAudioPlayer.src) {
                voiceAudioPlayer.playbackRate = val;
            }
            updateScriptStats();
        });

        pitchSlider.addEventListener('input', () => {
            const val = parseFloat(pitchSlider.value) || 1.0;
            pitchVal.textContent = val.toFixed(2);
        });

        resetTuningBtn.addEventListener('click', () => {
            const profile = VOICE_PROFILES[selectedVoice] || VOICE_PROFILES.Larry;
            speedSlider.value = profile.defaultSpeed.toFixed(2);
            pitchSlider.value = profile.defaultPitch.toFixed(2);
            speedVal.textContent = `${profile.defaultSpeed.toFixed(2)}x`;
            speedCycleBtn.textContent = `${profile.defaultSpeed.toFixed(1)}x`;
            pitchVal.textContent = profile.defaultPitch.toFixed(2);
            if (voiceAudioPlayer.src) {
                voiceAudioPlayer.playbackRate = profile.defaultSpeed;
            }
            updateScriptStats();
        });

        speedCycleBtn.addEventListener('click', () => {
            const speeds = [0.85, 1.0, 1.12, 1.25];
            const cur = parseFloat(speedSlider.value) || 1.0;
            const next = speeds.find(s => s > cur + 0.02) || speeds[0];
            speedSlider.value = next.toFixed(2);
            speedVal.textContent = `${next.toFixed(2)}x`;
            speedCycleBtn.textContent = `${next.toFixed(1)}x`;
            if (voiceAudioPlayer.src) {
                voiceAudioPlayer.playbackRate = next;
            }
            updateScriptStats();
        });

        instantPreviewBtn.addEventListener('click', runBrowserSpeechPreview);
        generateAiBtn.addEventListener('click', generateAiVoiceover);

        playPauseBtn.addEventListener('click', async () => {
            if (isBrowserSpeaking) {
                stopAllPlayback();
                return;
            }
            if (currentTrack && voiceAudioPlayer.src) {
                if (voiceAudioPlayer.paused) {
                    await playGeneratedTrack();
                } else {
                    voiceAudioPlayer.pause();
                    playPauseBtn.textContent = 'Play';
                    karaokeStatusTag.textContent = 'Paused';
                }
                return;
            }
            runBrowserSpeechPreview();
        });

        stopBtn.addEventListener('click', () => {
            stopAllPlayback();
            if (voiceAudioPlayer.src) {
                voiceAudioPlayer.currentTime = 0;
            }
            monitorScrubber.value = 0;
            monitorTimeReadout.textContent = `00:00 / ${formatClock(voiceAudioPlayer.duration || 0)}`;
            drawWaveform(0);
        });

        monitorScrubber.addEventListener('input', () => {
            const ratio = parseFloat(monitorScrubber.value) / 100;
            drawWaveform(ratio);
            if (currentTrack && voiceAudioPlayer.src && Number.isFinite(voiceAudioPlayer.duration)) {
                voiceAudioPlayer.currentTime = ratio * voiceAudioPlayer.duration;
                monitorTimeReadout.textContent = `${formatClock(voiceAudioPlayer.currentTime)} / ${formatClock(voiceAudioPlayer.duration)}`;
            }
        });

        voiceAudioPlayer.addEventListener('loadedmetadata', () => {
            monitorTimeReadout.textContent = `00:00 / ${formatClock(voiceAudioPlayer.duration || 0)}`;
        });

        voiceAudioPlayer.addEventListener('ended', () => {
            playPauseBtn.textContent = 'Play';
            karaokeStatusTag.textContent = 'Done';
            drawWaveform(1);
            setTimeout(() => highlightWordAtIndex(-1), 600);
        });

        downloadWavBtn.addEventListener('click', () => {
            if (!currentTrack || !currentTrack.url) {
                showToast('Pehle AI Voiceover generate karein!', 'error');
                return;
            }
            const a = document.createElement('a');
            a.href = currentTrack.url;
            a.download = currentTrack.filename || 'voiceover.wav';
            document.body.appendChild(a);
            a.click();
            a.remove();
            showToast(`${currentTrack.filename} download ho gayi!`, 'success');
        });

        // --- Initial Setup ---
        window.addEventListener('resize', syncWaveformCanvas);
        if ('speechSynthesis' in window) {
            window.speechSynthesis.onvoiceschanged = () => {};
        }
        window.addEventListener('load', () => {
            refreshApiKeyUi();
            selectVoicePersona('Larry', true);
            scriptTextarea.value = VIRAL_HOOK_SAMPLE;
            updateScriptStats();
            syncWaveformCanvas();
        });
    </script>
</body>
</html>
