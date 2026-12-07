 <!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BonTrack</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/tone/14.8.49/Tone.js"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        :root {
            --bg-color: #1a1a2e;
            --panel-bg: #16213e;
            --track-bg: #0f3460;
            --accent: #e94560;
            --grid-color-dark: rgba(255, 255, 255, 0.25);
            --grid-color-mid: rgba(255, 255, 255, 0.12);
            --grid-color-light: rgba(255, 255, 255, 0.04);
            --zoom: 1;
            --zoom-y: 1;
            --grid-major: 100px;
            --grid-beat: 50px;
            --grid-minor: 25px;
        }
        
        body {
            font-family: 'Inter', sans-serif;
            background-color: var(--bg-color);
            color: #fff;
            overflow: hidden;
            user-select: none;
        }

        /* Custom Scrollbar */
        ::-webkit-scrollbar { width: 8px; height: 8px; }
        ::-webkit-scrollbar-track { background: var(--panel-bg); }
        ::-webkit-scrollbar-thumb { background: #4a4e69; border-radius: 4px; }
        ::-webkit-scrollbar-thumb:hover { background: #9a8c98; }

        .timeline-grid {
            background-image: 
                linear-gradient(to right, var(--grid-color-dark) 1px, transparent 1px),
                linear-gradient(to right, var(--grid-color-mid) 1px, transparent 1px),
                linear-gradient(to right, var(--grid-color-light) 1px, transparent 1px);
            background-size: calc(var(--grid-major) * var(--zoom)) 100%, calc(var(--grid-beat) * var(--zoom)) 100%, calc(var(--grid-minor) * var(--zoom)) 100%;
            background-position: left top;
        }

        .track-lane {
            background-image: 
                linear-gradient(to right, var(--grid-color-dark) 1px, transparent 1px),
                linear-gradient(to right, var(--grid-color-mid) 1px, transparent 1px),
                linear-gradient(to right, var(--grid-color-light) 1px, transparent 1px);
            background-size: calc(var(--grid-major) * var(--zoom)) 100%, calc(var(--grid-beat) * var(--zoom)) 100%, calc(var(--grid-minor) * var(--zoom)) 100%; 
            border-bottom: 1px solid rgba(255,255,255,0.1);
            position: relative;
        }

        .playhead {
            position: absolute;
            top: 0;
            bottom: 0;
            width: 2px;
            background-color: #ff3366;
            z-index: 50;
            pointer-events: none;
            box-shadow: 0 0 10px #ff3366;
        }

        .playhead-triangle {
            position: absolute;
            top: 0;
            left: -5px;
            width: 0; 
            height: 0; 
            border-left: 6px solid transparent;
            border-right: 6px solid transparent;
            border-top: 10px solid #ff3366;
        }

        .audio-region {
            position: absolute;
            top: 10%;
            height: 80%;
            border-radius: 4px;
            box-shadow: inset 0 0 0 1px rgba(255,255,255,0.3);
            display: flex;
            align-items: center;
            padding: 0 5px;
            font-size: 0.75rem;
            overflow: hidden;
            cursor: pointer;
        }

        .audio-region:hover {
            filter: brightness(1.2);
        }

        .loop-handle {
            position: absolute;
            right: 0;
            top: 0;
            bottom: 0;
            width: 20px;
            background: rgba(0,0,0,0.3);
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: ew-resize;
            border-left: 1px solid rgba(255,255,255,0.2);
            z-index: 10;
        }
        .loop-handle:hover {
            background: rgba(0,0,0,0.5);
        }
        
        .modal {
            display: none;
            position: fixed;
            z-index: 1000;
            left: 0;
            top: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0,0,0,0.7);
        }

        #timelineRuler {
            cursor: pointer;
        }

        .piano-roll-grid {
            background-color: #0f172a;
            background-image: 
                linear-gradient(to right, rgba(255,255,255,0.25) 1px, transparent 1px),
                linear-gradient(to right, rgba(255,255,255,0.1) 1px, transparent 1px),
                linear-gradient(to right, rgba(255,255,255,0.03) 1px, transparent 1px),
                linear-gradient(to bottom, rgba(255,255,255,0.1) 1px, transparent 1px);
            background-size: calc(100px * var(--zoom)) 100%, calc(50px * var(--zoom)) 100%, calc(25px * var(--zoom)) 100%, 100% calc(20px * var(--zoom-y));
        }
        
        input[type=range] {
            -webkit-appearance: none;
            width: 60px;
            background: transparent;
        }
        input[type=range]::-webkit-slider-thumb {
            -webkit-appearance: none;
            height: 12px;
            width: 12px;
            border-radius: 50%;
            background: #fff;
            cursor: pointer;
            margin-top: -4px;
        }
        input[type=range]::-webkit-slider-runnable-track {
            width: 100%;
            height: 4px;
            cursor: pointer;
            background: rgba(255,255,255,0.3);
            border-radius: 2px;
        }
        
        .lasso-box {
            position: absolute;
            border: 1px dashed #e94560;
            background-color: rgba(233, 69, 96, 0.2);
            z-index: 50;
            pointer-events: none;
        }
    </style>
</head>
<body class="flex flex-col h-screen w-full">

    <!-- Top Bar -->
    <header class="bg-[#111827] border-b border-gray-700 p-2 flex justify-between items-center text-sm">
        <div class="flex items-center gap-4">
            <h1 class="font-bold text-xl text-transparent bg-clip-text bg-gradient-to-r from-purple-400 to-pink-600"><i class="fas fa-music mr-2"></i>BonTrack</h1>
            <input type="text" id="projectName" value="My Awesome Project" class="bg-transparent border-b border-gray-600 text-white focus:outline-none focus:border-pink-500 px-1">
        </div>
        <div class="flex gap-2">
            <div class="flex gap-1 border-r border-gray-600 pr-2 mr-1">
                <button onclick="undo()" class="px-3 py-1 bg-gray-700 hover:bg-gray-600 rounded text-xs font-semibold transition" title="Undo"><i class="fas fa-undo"></i></button>
                <button onclick="redo()" class="px-3 py-1 bg-gray-700 hover:bg-gray-600 rounded text-xs font-semibold transition" title="Redo"><i class="fas fa-redo"></i></button>
            </div>
            <div class="relative inline-block text-left border-r border-gray-600 pr-2 mr-1">
                <button onclick="document.getElementById('quantizeMenu').classList.toggle('hidden')" class="px-3 py-1 bg-indigo-600 hover:bg-indigo-500 rounded text-xs font-semibold transition shadow-lg flex items-center" title="Quantize">
                    <i class="fas fa-magnet mr-1"></i> Quantize <i class="fas fa-caret-down ml-1"></i>
                </button>
                <div id="quantizeMenu" class="hidden absolute right-0 mt-2 w-32 bg-gray-800 rounded-md shadow-lg z-50 border border-gray-600 overflow-hidden">
                    <button onclick="applyQuantize(4)" class="block w-full text-left px-4 py-2 text-xs text-white hover:bg-gray-700">1/1 Note</button>
                    <button onclick="applyQuantize(2)" class="block w-full text-left px-4 py-2 text-xs text-white hover:bg-gray-700">1/2 Note</button>
                    <button onclick="applyQuantize(1)" class="block w-full text-left px-4 py-2 text-xs text-white hover:bg-gray-700">1/4 Note</button>
                    <button onclick="applyQuantize(0.5)" class="block w-full text-left px-4 py-2 text-xs text-white hover:bg-gray-700">1/8 Note</button>
                    <button onclick="applyQuantize(0.25)" class="block w-full text-left px-4 py-2 text-xs text-white hover:bg-indigo-600 bg-gray-700 font-bold">1/16 Note (Def)</button>
                </div>
            </div>
            <button onclick="saveProject()" class="px-3 py-1 bg-blue-600 hover:bg-blue-500 rounded text-xs font-semibold shadow-lg transition"><i class="fas fa-save mr-1"></i> Save</button>
            <button onclick="loadProject()" class="px-3 py-1 bg-green-600 hover:bg-green-500 rounded text-xs font-semibold shadow-lg transition"><i class="fas fa-folder-open mr-1"></i> Load</button>
            <button onclick="openImportModal()" class="px-3 py-1 bg-gray-700 hover:bg-gray-600 rounded text-xs font-semibold transition"><i class="fas fa-file-import mr-1"></i> Import</button>
            <button onclick="openExportModal()" class="px-3 py-1 bg-gray-700 hover:bg-gray-600 rounded text-xs font-semibold transition"><i class="fas fa-file-export mr-1"></i> Export</button>
            <button onclick="startMidiCalibration()" class="px-3 py-1 bg-purple-600 hover:bg-purple-500 rounded text-xs font-semibold transition shadow-lg"><i class="fas fa-sliders-h mr-1"></i> Device Setup</button>
        </div>
    </header>

    <!-- Transport Bar -->
    <section class="bg-[#1f2937] p-3 flex justify-between items-center border-b border-gray-700 shadow-md">
        <div class="flex items-center gap-4 text-xs font-mono bg-black px-4 py-2 rounded-lg border border-gray-600 shadow-inner">
            <div id="timeDisplay" class="text-green-400 text-lg">00:00:00</div>
            <div class="border-l border-gray-600 h-6 mx-2"></div>
            <div class="flex flex-col">
                <span class="text-gray-400 text-[10px]">TEMPO</span>
                <div class="flex items-center text-white">
                    <input type="number" id="tempoDisplay" value="120" min="40" max="300" onchange="updateTempo(this.value)" class="bg-transparent text-white w-12 outline-none font-mono text-sm">
                    <span class="text-xs ml-1">BPM</span>
                </div>
            </div>
            <div class="border-l border-gray-600 h-6 mx-2"></div>
            <div class="flex flex-col text-center cursor-pointer hover:bg-gray-800 px-2 py-1 rounded transition" onclick="openTimeSigModal()">
                <span class="text-gray-400 text-[10px]">TIME SIG</span>
                <div id="timeSigDisplay" class="text-white text-sm font-bold">4/4</div>
            </div>
            <div class="border-l border-gray-600 h-6 mx-2"></div>
            <div class="flex flex-col">
                <span class="text-gray-400 text-[10px]">UNITS</span>
                <select id="rulerMode" onchange="updateRulerMode(this.value)" class="bg-transparent text-white outline-none cursor-pointer text-xs">
                    <option value="bars">Bars</option>
                    <option value="time">Time</option>
                </select>
            </div>
        </div>

        <div class="flex items-center gap-3">
            <button onclick="rewind()" class="w-10 h-10 rounded-full bg-gray-700 hover:bg-gray-600 flex items-center justify-center transition shadow-lg"><i class="fas fa-backward text-white"></i></button>
            <button onclick="stop()" class="w-10 h-10 rounded-full bg-gray-700 hover:bg-gray-600 flex items-center justify-center transition shadow-lg"><i class="fas fa-stop text-white"></i></button>
            <button id="playBtn" onclick="togglePlay()" class="w-14 h-14 rounded-full bg-green-500 hover:bg-green-400 flex items-center justify-center transition shadow-[0_0_15px_rgba(34,197,94,0.4)]"><i class="fas fa-play text-white text-xl"></i></button>
            <button onclick="fastForward()" class="w-10 h-10 rounded-full bg-gray-700 hover:bg-gray-600 flex items-center justify-center transition shadow-lg"><i class="fas fa-forward text-white"></i></button>
            <button onclick="toggleRecord()" id="recordBtn" class="w-10 h-10 rounded-full bg-gray-700 hover:bg-red-900 flex items-center justify-center transition shadow-lg ml-2 border border-red-500"><i class="fas fa-circle text-red-500"></i></button>
        </div>

        <div class="flex items-center gap-4">
            <div class="flex flex-col items-center justify-center">
                <button id="metroBtn" onclick="toggleMetronome()" class="px-3 py-1 rounded bg-blue-600 hover:bg-blue-500 text-white text-xs flex items-center gap-1 transition"><i class="fas fa-metronome"></i> Click</button>
                <div class="flex items-center gap-1 mt-1 w-full" title="Click Track Volume & Subdivisions">
                    <i class="fas fa-volume-down text-[8px] text-gray-400"></i>
                    <input type="range" id="metroVol" min="-40" max="10" value="0" oninput="updateMetroVol(this.value)" class="flex-1 w-12" style="width: 30px;">
                    <select id="metroSub" onchange="if(isPlaying){stop();togglePlay();}" class="bg-gray-800 text-[10px] text-gray-300 rounded outline-none border border-gray-600 px-1 py-0.5 ml-1 h-5 cursor-pointer">
                        <option value="1m">Bar</option>
                        <option id="beatOption" value="4n" selected>♩ (Beat)</option>
                        <option value="8n">♪ (Quaver)</option>
                        <option value="16n">♬ (16th)</option>
                    </select>
                </div>
            </div>
            <div id="midiStatus" class="text-xs text-yellow-400 cursor-pointer" onclick="alert('Plug in a USB MIDI Keyboard. If blocked, run this file locally.')"><i class="fas fa-plug"></i> MIDI Searching...</div>
        </div>
    </section>

    <!-- Main Workspace -->
    <main class="flex-1 flex overflow-hidden">
        
        <!-- Left Sidebar (Track Headers) -->
        <aside class="w-64 bg-[#111827] border-r border-gray-700 flex flex-col z-20">
            <div id="trackHeaders" class="flex-1 overflow-y-auto">
                <!-- Tracks will be injected here -->
            </div>
            <div class="p-4 border-t border-gray-700 flex flex-col gap-2">
                <button onclick="addTrack()" class="w-full py-2 bg-gradient-to-r from-purple-500 to-indigo-600 hover:from-purple-400 hover:to-indigo-500 rounded font-semibold shadow-lg transition"><i class="fas fa-plus mr-2"></i>Add Track</button>
                <button onclick="openDrumMachine()" class="w-full py-2 bg-gray-700 hover:bg-gray-600 rounded font-semibold border border-gray-500 shadow transition"><i class="fas fa-th mr-2 text-pink-400"></i>Draw Beat</button>
            </div>
        </aside>

        <!-- Timeline Area -->
        <section class="flex-1 flex flex-col bg-[#1f2937] relative overflow-hidden" id="timelineContainer">
            <!-- Timeline Ruler -->
            <div class="h-8 bg-[#111827] border-b border-gray-700 relative timeline-grid text-xs text-gray-400 select-none overflow-hidden" id="timelineRuler">
                <div class="playhead" id="playhead">
                    <div class="playhead-triangle"></div>
                </div>
                <!-- Bar numbers injected via JS -->
            </div>
            
            <!-- Track Lanes -->
            <div id="trackLanes" class="flex-1 overflow-y-auto overflow-x-auto relative scroll-smooth">
                <!-- Lanes injected here -->
            </div>

            <!-- Zoom Controls -->
            <div class="absolute bottom-4 right-4 flex bg-gray-800 rounded-lg shadow-xl border border-gray-700 overflow-hidden z-30">
                <button onclick="changeZoom(-0.1)" class="w-8 h-8 flex items-center justify-center hover:bg-gray-700 transition"><i class="fas fa-search-minus"></i></button>
                <div class="w-px bg-gray-600"></div>
                <button onclick="changeZoom(0.1)" class="w-8 h-8 flex items-center justify-center hover:bg-gray-700 transition"><i class="fas fa-search-plus"></i></button>
            </div>
        </section>

        <!-- Right Sidebar (Loop Library) -->
        <aside id="loopLibrary" class="w-12 bg-[#111827] border-l border-gray-700 flex flex-col z-20 transition-all duration-300">
            <div class="p-3 bg-[#1f2937] border-b border-gray-700 font-semibold text-sm flex items-center justify-center cursor-pointer hover:bg-gray-800 transition" onclick="toggleLoopLibrary()" title="Toggle Loop Library">
                <i class="fas fa-drum text-pink-500"></i>
                <span id="loopLibTitle" class="hidden ml-2 whitespace-nowrap">Loops</span>
            </div>
            <div id="loopLibContent" class="flex-1 overflow-y-auto p-2 gap-2 flex-col pb-10 hidden">
                <div class="text-[10px] font-bold text-gray-400 uppercase tracking-wider mb-1 mt-1">Acoustic Kits</div>
                
                <!-- Acoustic Reggae -->
                <div class="bg-gray-800 p-2 rounded border border-gray-700 cursor-grab hover:bg-gray-700 text-xs flex items-center justify-between" draggable="true" ondragstart="dragLoop(event, 'Acoustic Reggae 1', '#10b981')">
                    <span>Reggae 1</span> <button onclick="previewLoop('Acoustic Reggae 1')" class="text-green-400 hover:text-green-300"><i class="fas fa-play-circle"></i></button>
                </div>
                
                <!-- Acoustic Jazz Swing -->
                <div class="bg-gray-800 p-2 rounded border border-gray-700 cursor-grab hover:bg-gray-700 text-xs flex items-center justify-between" draggable="true" ondragstart="dragLoop(event, 'Acoustic Jazz Swing 1', '#60a5fa')">
                    <span>Jazz Swing</span> <button onclick="previewLoop('Acoustic Jazz Swing 1')" class="text-blue-400 hover:text-blue-300"><i class="fas fa-play-circle"></i></button>
                </div>
                
                <!-- Acoustic Blues Shuffle -->
                <div class="bg-gray-800 p-2 rounded border border-gray-700 cursor-grab hover:bg-gray-700 text-xs flex items-center justify-between" draggable="true" ondragstart="dragLoop(event, 'Acoustic Blues Shuffle 1', '#fbbf24')">
                    <span>Blues Shuffle</span> <button onclick="previewLoop('Acoustic Blues Shuffle 1')" class="text-yellow-400 hover:text-yellow-300"><i class="fas fa-play-circle"></i></button>
                </div>

                <!-- Acoustic Rock -->
                <div class="bg-gray-800 p-2 rounded border border-gray-700 cursor-grab hover:bg-gray-700 text-xs flex items-center justify-between" draggable="true" ondragstart="dragLoop(event, 'Acoustic Rock Beat 1', '#f87171')">
                    <span>Rock Beat</span> <button onclick="previewLoop('Acoustic Rock Beat 1')" class="text-red-400 hover:text-red-300"><i class="fas fa-play-circle"></i></button>
                </div>

                <!-- Acoustic Hip Hop -->
                <div class="bg-gray-800 p-2 rounded border border-gray-700 cursor-grab hover:bg-gray-700 text-xs flex items-center justify-between" draggable="true" ondragstart="dragLoop(event, 'Acoustic Hip Hop Beat 1', '#a78bfa')">
                    <span>Hip Hop Beat</span> <button onclick="previewLoop('Acoustic Hip Hop Beat 1')" class="text-purple-400 hover:text-purple-300"><i class="fas fa-play-circle"></i></button>
                </div>

                <div class="text-[10px] font-bold text-gray-400 uppercase tracking-wider mb-1 mt-3">Synth Kits</div>
                
                <!-- Synth Reggae -->
                <div class="bg-gray-800 p-2 rounded border border-gray-700 cursor-grab hover:bg-gray-700 text-xs flex items-center justify-between" draggable="true" ondragstart="dragLoop(event, 'Synth Reggae 1', '#10b981')">
                    <span>Reggae 1</span> <button onclick="previewLoop('Synth Reggae 1')" class="text-green-400 hover:text-green-300"><i class="fas fa-play-circle"></i></button>
                </div>
                <div class="bg-gray-800 p-2 rounded border border-gray-700 cursor-grab hover:bg-gray-700 text-xs flex items-center justify-between" draggable="true" ondragstart="dragLoop(event, 'Synth Reggae 2', '#059669')">
                    <span>Reggae 2</span> <button onclick="previewLoop('Synth Reggae 2')" class="text-green-500 hover:text-green-400"><i class="fas fa-play-circle"></i></button>
                </div>
                
                <!-- Synth Rock -->
                <div class="bg-gray-800 p-2 rounded border border-gray-700 cursor-grab hover:bg-gray-700 text-xs flex items-center justify-between" draggable="true" ondragstart="dragLoop(event, 'Synth Rock Beat 1', '#f87171')">
                    <span>Rock Beat 1</span> <button onclick="previewLoop('Synth Rock Beat 1')" class="text-red-400 hover:text-red-300"><i class="fas fa-play-circle"></i></button>
                </div>
                <div class="bg-gray-800 p-2 rounded border border-gray-700 cursor-grab hover:bg-gray-700 text-xs flex items-center justify-between" draggable="true" ondragstart="dragLoop(event, 'Synth Rock Beat 2', '#dc2626')">
                    <span>Rock Beat 2</span> <button onclick="previewLoop('Synth Rock Beat 2')" class="text-red-500 hover:text-red-400"><i class="fas fa-play-circle"></i></button>
                </div>

                <!-- Synth Hip Hop / Trap -->
                <div class="bg-gray-800 p-2 rounded border border-gray-700 cursor-grab hover:bg-gray-700 text-xs flex items-center justify-between" draggable="true" ondragstart="dragLoop(event, 'Synth Hip Hop Beat 1', '#a78bfa')">
                    <span>Hip Hop Beat</span> <button onclick="previewLoop('Synth Hip Hop Beat 1')" class="text-purple-400 hover:text-purple-300"><i class="fas fa-play-circle"></i></button>
                </div>
                <div class="bg-gray-800 p-2 rounded border border-gray-700 cursor-grab hover:bg-gray-700 text-xs flex items-center justify-between" draggable="true" ondragstart="dragLoop(event, 'Synth Hip Hop Beat 2 (Trap)', '#8b5cf6')">
                    <span>Trap Beat</span> <button onclick="previewLoop('Synth Hip Hop Beat 2 (Trap)')" class="text-purple-500 hover:text-purple-400"><i class="fas fa-play-circle"></i></button>
                </div>

                <!-- Synth Funk & House -->
                <div class="bg-gray-800 p-2 rounded border border-gray-700 cursor-grab hover:bg-gray-700 text-xs flex items-center justify-between" draggable="true" ondragstart="dragLoop(event, 'Synth Funk Beat 1', '#f59e0b')">
                    <span>Funk Beat</span> <button onclick="previewLoop('Synth Funk Beat 1')" class="text-yellow-400 hover:text-yellow-300"><i class="fas fa-play-circle"></i></button>
                </div>
                <div class="bg-gray-800 p-2 rounded border border-gray-700 cursor-grab hover:bg-gray-700 text-xs flex items-center justify-between" draggable="true" ondragstart="dragLoop(event, 'Synth House Beat 1', '#06b6d4')">
                    <span>House Beat</span> <button onclick="previewLoop('Synth House Beat 1')" class="text-cyan-400 hover:text-cyan-300"><i class="fas fa-play-circle"></i></button>
                </div>

                <!-- Synth Latin -->
                <div class="bg-gray-800 p-2 rounded border border-gray-700 cursor-grab hover:bg-gray-700 text-xs flex items-center justify-between" draggable="true" ondragstart="dragLoop(event, 'Synth Bossa Nova 1', '#ec4899')">
                    <span>Bossa Nova</span> <button onclick="previewLoop('Synth Bossa Nova 1')" class="text-pink-400 hover:text-pink-300"><i class="fas fa-play-circle"></i></button>
                </div>
            </div>
        </aside>
    </main>

    <!-- Piano Roll / Edit Mode (Hidden by default) -->
    <div id="pianoRoll" class="h-64 bg-[#0f172a] border-t border-gray-600 flex flex-col hidden absolute bottom-0 left-0 w-full z-40">
        <div class="bg-gray-800 px-4 py-1 border-b border-gray-700 flex justify-between items-center text-xs">
            <span class="font-semibold" id="editTrackName">Piano Roll - Track 1</span>
            <div class="flex items-center gap-3">
                <div class="flex bg-gray-700 rounded border border-gray-600 overflow-hidden text-[10px]">
                    <span class="px-2 py-1 bg-gray-800 text-gray-400 border-r border-gray-600">Zoom X</span>
                    <button onclick="changeZoom(-0.1)" class="px-2 py-1 hover:bg-gray-600 transition"><i class="fas fa-minus"></i></button>
                    <button onclick="changeZoom(0.1)" class="px-2 py-1 hover:bg-gray-600 transition border-l border-gray-600"><i class="fas fa-plus"></i></button>
                </div>
                <div class="flex bg-gray-700 rounded border border-gray-600 overflow-hidden text-[10px]">
                    <span class="px-2 py-1 bg-gray-800 text-gray-400 border-r border-gray-600">Zoom Y</span>
                    <button onclick="changeZoomY(-0.1)" class="px-2 py-1 hover:bg-gray-600 transition"><i class="fas fa-minus"></i></button>
                    <button onclick="changeZoomY(0.1)" class="px-2 py-1 hover:bg-gray-600 transition border-l border-gray-600"><i class="fas fa-plus"></i></button>
                </div>
                <button onclick="closePianoRoll()" class="hover:text-red-400 ml-2 font-semibold"><i class="fas fa-times"></i> Close</button>
            </div>
        </div>
        <div class="flex-1 flex overflow-hidden">
            <div class="w-16 bg-gray-800 border-r border-gray-700 flex flex-col text-[10px] overflow-hidden" id="pianoKeys">
                <!-- Keys -->
            </div>
            <div class="flex-1 piano-roll-grid relative overflow-auto" id="pianoGrid">
                <!-- Notes go here -->
            </div>
        </div>
    </div>

    <!-- Message Modal -->
    <div id="msgModal" class="modal flex items-center justify-center">
        <div class="bg-gradient-to-br from-indigo-900 to-purple-900 p-8 rounded-2xl shadow-[0_0_30px_rgba(233,69,96,0.3)] border border-pink-500 text-center max-w-md transform transition-all">
            <h2 id="msgTitle" class="text-3xl font-extrabold mb-4 text-transparent bg-clip-text bg-gradient-to-r from-pink-400 to-yellow-400">Welcome to BonTrack</h2>
            <p id="msgText" class="text-gray-200 mb-8 text-lg font-medium"></p>
            <div class="flex justify-center gap-4">
                <button onclick="startMidiCalibrationFromModal()" class="px-6 py-3 bg-gradient-to-r from-blue-500 to-indigo-600 hover:from-blue-400 hover:to-indigo-500 rounded-full font-bold text-white shadow-[0_0_15px_rgba(59,130,246,0.5)] transition-all hover:scale-105">Device Setup</button>
                <button onclick="closeModal()" class="px-6 py-3 bg-gradient-to-r from-pink-500 to-purple-600 hover:from-pink-400 hover:to-purple-500 rounded-full font-bold text-white shadow-[0_0_15px_rgba(236,72,153,0.5)] transition-all hover:scale-105">Let's Jam!</button>
            </div>
        </div>
    </div>

    <!-- Load Project Modal -->
    <div id="loadModal" class="modal items-center justify-center">
        <div class="bg-gray-800 p-6 rounded-xl border border-gray-600 max-w-sm w-full shadow-2xl flex flex-col max-h-[80vh]">
            <h2 class="text-xl font-bold mb-4 text-center"><i class="fas fa-folder-open text-green-400 mr-2"></i>Load Project</h2>
            
            <button onclick="document.getElementById('fileLoadInput').click()" class="px-4 py-2 bg-blue-600 hover:bg-blue-500 rounded font-bold w-full transition mb-4 shadow-lg">
                <i class="fas fa-upload mr-2"></i> Load from Computer (.bontrack)
            </button>
            <input type="file" id="fileLoadInput" accept=".bontrack,.json" class="hidden" onchange="processFileLoad(event)">

            <div class="text-xs text-gray-400 mb-2 font-bold uppercase tracking-wider">Browser Storage</div>
            <div id="projectList" class="flex-1 overflow-y-auto mb-4 min-h-[150px] border border-gray-700 p-2 rounded bg-gray-900 custom-scrollbar">
                <!-- Projects injected here -->
            </div>
            <button onclick="closeLoadModal()" class="px-4 py-2 bg-gray-600 hover:bg-gray-500 rounded font-bold w-full transition">Cancel</button>
        </div>
    </div>

    <!-- Save Modal -->
    <div id="saveModal" class="modal items-center justify-center">
        <div class="bg-gray-800 p-6 rounded-xl border border-gray-600 text-center max-w-sm w-full shadow-2xl">
            <h2 class="text-xl font-bold mb-4"><i class="fas fa-save text-blue-400 mr-2"></i>Save Project</h2>
            <div class="mb-4">
                <label class="block text-left text-xs text-gray-400 mb-1">Project Name</label>
                <input type="text" id="saveFileName" class="w-full bg-gray-900 border border-gray-700 text-white rounded p-2 focus:outline-none focus:border-blue-500" value="My Awesome Project">
            </div>
            <div class="flex flex-col gap-2 mb-6">
                <button onclick="downloadProjectFile()" class="px-4 py-2 bg-gray-700 hover:bg-gray-600 border border-gray-500 rounded text-left flex justify-between items-center group transition">
                    <span><i class="fas fa-laptop text-blue-400 mr-2"></i> Save to Computer</span>
                    <i class="fas fa-download opacity-0 group-hover:opacity-100 transition"></i>
                </button>
            </div>
            <button onclick="closeSaveModal()" class="px-4 py-2 bg-gray-600 hover:bg-gray-500 rounded font-bold w-full transition">Cancel</button>
        </div>
    </div>

    <!-- Import Modal -->
    <div id="importModal" class="modal items-center justify-center">
        <div class="bg-gray-800 p-6 rounded-xl border border-gray-600 text-center max-w-sm w-full shadow-2xl">
            <h2 class="text-xl font-bold mb-4"><i class="fas fa-file-import text-blue-400 mr-2"></i>Import File</h2>
            <p class="text-xs text-gray-400 mb-4">Supported formats: MIDI, WAV, MP3, MusicXML</p>
            <input type="file" id="importFile" accept=".mid,.midi,.wav,.mp3,.xml,.mxl" class="mb-4 block w-full text-sm text-gray-400 file:mr-4 file:py-2 file:px-4 file:rounded-full file:border-0 file:text-sm file:font-semibold file:bg-blue-600 file:text-white hover:file:bg-blue-500 cursor-pointer">
            <div class="flex justify-between gap-2 mt-6">
                <button onclick="closeImportModal()" class="px-4 py-2 bg-gray-600 hover:bg-gray-500 rounded font-bold w-1/2">Cancel</button>
                <button onclick="processImport()" class="px-4 py-2 bg-blue-600 hover:bg-blue-500 rounded font-bold w-1/2">Import</button>
            </div>
        </div>
    </div>

    <!-- Export Modal -->
    <div id="exportModal" class="modal items-center justify-center">
        <div class="bg-gray-800 p-6 rounded-xl border border-gray-600 text-center max-w-sm w-full shadow-2xl">
            <h2 class="text-xl font-bold mb-4"><i class="fas fa-file-export text-green-400 mr-2"></i>Export Project</h2>
            
            <div class="text-left text-xs text-gray-400 mb-2 uppercase font-bold tracking-wider">1. Select Format</div>
            <div class="flex flex-col gap-2 mb-4">
                <select id="exportFormat" class="w-full bg-gray-900 border border-gray-700 text-white rounded p-2 focus:outline-none focus:border-green-500">
                    <option value="WAV">WAV Audio (.wav)</option>
                    <option value="MP3">MP3 Audio (.mp3) - Pro</option>
                    <option value="MIDI">MIDI Data (.mid) - Pro</option>
                    <option value="MusicXML">MusicXML (.xml) - Pro</option>
                </select>
            </div>

            <div class="text-left text-xs text-gray-400 mb-2 uppercase font-bold tracking-wider">2. Select Destination</div>
            <div class="flex flex-col gap-2 mb-6">
                <button onclick="processExport('Local')" class="px-4 py-2 bg-gray-700 hover:bg-gray-600 border border-gray-500 rounded text-left flex justify-between items-center group transition">
                    <span><i class="fas fa-laptop text-blue-400 mr-2"></i> Download to Computer</span>
                    <i class="fas fa-download opacity-0 group-hover:opacity-100 transition"></i>
                </button>
                <button onclick="processExport('Google Drive')" class="px-4 py-2 bg-gray-700 hover:bg-gray-600 border border-gray-500 rounded text-left flex justify-between items-center group transition">
                    <span><i class="fab fa-google-drive text-green-400 mr-2"></i> Export to Google Drive</span>
                    <span class="text-[10px] bg-gray-900 px-2 py-0.5 rounded text-gray-400 border border-gray-700">Edu</span>
                </button>
                <button onclick="processExport('Google Classroom')" class="px-4 py-2 bg-gray-700 hover:bg-gray-600 border border-gray-500 rounded text-left flex justify-between items-center group transition">
                    <span><i class="fas fa-chalkboard-teacher text-yellow-400 mr-2"></i> Export to Classroom</span>
                    <span class="text-[10px] bg-gray-900 px-2 py-0.5 rounded text-gray-400 border border-gray-700">Edu</span>
                </button>
            </div>
            <button onclick="closeExportModal()" class="px-4 py-2 bg-gray-600 hover:bg-gray-500 rounded font-bold w-full transition">Cancel</button>
        </div>
    </div>

    <!-- Drum Machine Modal -->
    <div id="drumMachineModal" class="modal items-center justify-center">
        <div class="bg-gray-800 p-6 rounded-xl border border-gray-600 max-w-4xl w-full shadow-2xl">
            <h2 class="text-xl font-bold mb-4 text-center"><i class="fas fa-th text-pink-400 mr-2"></i>Draw Drum Beat (1 Bar)</h2>
            <div id="drumGridContainer" class="flex flex-col gap-2 mb-4 bg-gray-900 p-4 rounded border border-gray-700 overflow-x-auto min-w-max">
                <!-- Grid injected here -->
            </div>
            <div class="flex justify-between gap-2 mt-4">
                <button onclick="closeDrumMachine()" class="px-4 py-2 bg-gray-600 hover:bg-gray-500 rounded font-bold w-1/3 transition">Cancel</button>
                <button onclick="clearDrumGrid()" class="px-4 py-2 bg-red-600 hover:bg-red-500 rounded font-bold w-1/3 transition">Clear All</button>
                <button onclick="insertDrumBeat()" class="px-4 py-2 bg-green-600 hover:bg-green-500 rounded font-bold w-1/3 transition">Insert to Track</button>
            </div>
        </div>
    </div>

    <!-- Time Signature Modal -->
    <div id="timeSigModal" class="modal items-center justify-center z-[1100]">
        <div class="bg-gray-800 p-6 rounded-xl border border-gray-600 text-center max-w-xs w-full shadow-2xl">
            <h2 class="text-xl font-bold mb-4"><i class="fas fa-music text-purple-400 mr-2"></i>Time Signature</h2>
            <div class="flex justify-center items-center gap-4 text-2xl mb-6 font-mono">
                <input type="number" id="tsTop" min="1" max="9" value="4" class="w-16 bg-gray-900 border border-gray-700 text-white rounded p-2 text-center focus:outline-none focus:border-purple-500">
                <span class="text-gray-400">/</span>
                <select id="tsBottom" class="w-20 bg-gray-900 border border-gray-700 text-white rounded p-2 text-center focus:outline-none focus:border-purple-500 cursor-pointer">
                    <option value="2">2</option>
                    <option value="3">3</option>
                    <option value="4" selected>4</option>
                    <option value="8">8</option>
                    <option value="16">16</option>
                </select>
            </div>
            <div class="flex justify-between gap-2">
                <button onclick="closeTimeSigModal()" class="px-4 py-2 bg-gray-600 hover:bg-gray-500 rounded font-bold w-1/2 transition">Cancel</button>
                <button onclick="applyTimeSignature()" class="px-4 py-2 bg-purple-600 hover:bg-purple-500 rounded font-bold w-1/2 transition">Apply</button>
            </div>
        </div>
    </div>

    <script>
        // State
        const defaultColors = ['#e94560', '#10b981', '#3b82f6', '#8b5cf6', '#f59e0b', '#ec4899', '#06b6d4', '#84cc16'];
        let tracks = [];
        let isPlaying = false;
        let isRecording = false;
        let metronomeEnabled = true;
        let playheadPos = 0; // in pixels
        let zoom = 1;
        let zoomY = 1;
        let animationFrame;
        let tempo = 120;
        let midiCalibrationState = 'none'; // 'none', 'lowest', 'highest'
        let midiLowestNote = 21; // Standard A0
        let midiHighestNote = 108; // Standard C8
        
        let undoStack = [];
        let redoStack = [];
        let selectedRegion = { trackId: null, regionId: null };
        let selectedNoteIds = new Set();
        let loopLibOpen = false;
        let clipboardRegion = null;
        
        let activeRecording = {};
        let recordedNotes = [];
        let recordingStartTime = 0;
        let recordTimeoutId;
        let rulerMode = 'bars';
        let timeSigTop = 4;
        let timeSigBottom = 4;
        
        function getBeatWidth() {
            // Base resolution: 1 Quarter Note = 25px. Adjust if bottom is not 4.
            return 25 * (4 / timeSigBottom);
        }
        
        function getBarWidth() {
            return getBeatWidth() * timeSigTop;
        }

        function updateRulerMode(mode) {
            rulerMode = mode;
            const root = document.documentElement;
            if (mode === 'time') {
                const pxPerSec = (tempo / 60) * 25; 
                root.style.setProperty('--grid-major', `${pxPerSec}px`);
                root.style.setProperty('--grid-beat', `${pxPerSec / 4}px`);
                root.style.setProperty('--grid-minor', `${pxPerSec / 8}px`);
            } else {
                const beatPx = getBeatWidth();
                const barPx = getBarWidth();
                root.style.setProperty('--grid-major', `${barPx}px`);
                root.style.setProperty('--grid-beat', `${beatPx}px`);
                root.style.setProperty('--grid-minor', `${beatPx / 2}px`);
            }
            setupTimeline();
        }

        // Base patterns (16th notes) with Velocities [step, velocity]
        const basePatterns = {
            'Reggae 1': { 
                k:[[8, 1]], 
                s:[[8, 1], [11, 0.4]], 
                h:[[0, 0.6], [2, 0.9], [4, 0.6], [6, 0.9], [8, 0.6], [10, 0.9], [12, 0.6], [14, 0.9]] 
            }, 
            'Reggae 2': { 
                k:[[0, 1], [8, 1]], 
                s:[[8, 1], [14, 0.5]], 
                h:[[0, 0.6], [2, 0.9], [4, 0.6], [6, 0.9], [8, 0.6], [10, 0.9], [12, 0.6], [14, 0.9]] 
            }, 
            'Jazz Swing 1': { 
                k:[[0, 0.3], [4, 0.2], [8, 0.3], [12, 0.2]], 
                s:[[5, 0.5], [10, 0.8], [13, 0.4]], 
                h:[[0, 0.9], [4, 1], [6, 0.5], [8, 0.9], [12, 1], [14, 0.5]] 
            }, 
            'Blues Shuffle 1': { 
                k:[[0, 1], [3, 0.4], [4, 0.7], [7, 0.4], [8, 1], [11, 0.4], [12, 0.7], [15, 0.4]], 
                s:[[4, 1], [12, 1]], 
                h:[[0, 0.8], [3, 0.5], [4, 0.8], [7, 0.5], [8, 0.8], [11, 0.5], [12, 0.8], [15, 0.5]] 
            }, 
            'Rock Beat 1': { 
                k:[[0, 1], [8, 1], [10, 0.6]], 
                s:[[4, 1], [12, 1], [15, 0.5]], 
                h:[[0, 0.9], [2, 0.6], [4, 0.9], [6, 0.6], [8, 0.9], [10, 0.6], [12, 0.9], [14, 0.6]] 
            }, 
            'Hip Hop Beat 1': { 
                k:[[0, 1], [5, 0.7], [8, 0.9], [11, 0.7]], 
                s:[[4, 1], [12, 1]], 
                h:[[0, 0.9], [2, 0.5], [4, 0.8], [6, 0.5], [8, 0.9], [10, 0.5], [12, 0.8], [14, 0.5], [15, 0.4]] 
            },
            'Rock Beat 2': { 
                k:[[0, 1], [7, 0.6], [8, 1], [10, 0.6]], 
                s:[[4, 1], [12, 1]], 
                h:[[0, 0.9], [2, 0.9], [4, 0.9], [6, 0.9], [8, 0.9], [10, 0.9], [12, 0.9], [14, 0.9]] 
            },
            'Hip Hop Beat 2 (Trap)': { 
                k:[[0, 1], [11, 0.8]], 
                s:[[4, 1], [12, 1]], 
                h:[[0, 0.8], [1, 0.5], [2, 0.8], [3, 0.5], [4, 0.8], [5, 0.5], [6, 0.8], [7, 0.5], [8, 0.8], [9, 0.5], [10, 0.8], [11, 0.5], [12, 0.8], [13, 0.5], [14, 0.8], [15, 0.5]] 
            },
            'Funk Beat 1': { 
                k:[[0, 1], [9, 0.7], [10, 0.8]], 
                s:[[4, 1], [7, 0.4], [11, 0.5], [12, 1], [14, 0.4]], 
                h:[[0, 0.8], [2, 0.9], [4, 0.6], [6, 0.9], [8, 0.8], [10, 0.9], [12, 0.6], [14, 0.9]] 
            },
            'House Beat 1': { 
                k:[[0, 1], [4, 1], [8, 1], [12, 1]], 
                s:[[4, 1], [12, 1]], 
                h:[[2, 0.8], [6, 0.8], [10, 0.8], [14, 0.8]] 
            },
            'Bossa Nova 1': { 
                k:[[0, 1], [3, 0.4], [4, 1], [7, 0.4], [8, 1], [11, 0.4], [12, 1], [15, 0.4]], 
                s:[[0, 0.9], [3, 0.5], [6, 0.9], [10, 0.7], [13, 0.9]], 
                h:[[0, 0.7], [2, 0.7], [4, 0.7], [6, 0.7], [8, 0.7], [10, 0.7], [12, 0.7], [14, 0.7]] 
            }
        };

        const DRUM_PATTERNS = {};
        Object.keys(basePatterns).forEach(name => {
            DRUM_PATTERNS['Acoustic ' + name] = { ...basePatterns[name], kitType: 'acoustic' };
            DRUM_PATTERNS['Synth ' + name] = { ...basePatterns[name], kitType: 'synth' };
        });

        const instrumentCategories = {
            'Keyboards': ['Piano', 'Electric Piano', 'Synth', 'Organ'],
            'Strings': ['Violin', 'Cello', 'Double Bass', 'Electric Guitar', 'Acoustic Guitar'],
            'Percussion': ['Acoustic Drums', 'Synth Drums', 'Timpani', 'Bells', 'Xylophone'],
            'Brass': ['Trumpet', 'French Horn'],
            'Woodwinds': ['Flute', 'Clarinet', 'Oboe', 'Saxophone']
        };

        // Undo / Redo System
        function saveState() {
            undoStack.push(JSON.parse(JSON.stringify(tracks)));
            redoStack = []; // Clear redo stack on new action
            if(undoStack.length > 50) undoStack.shift(); // Limit history to 50 steps
        }

        function refreshPianoRoll() {
            const roll = document.getElementById('pianoRoll');
            // If piano roll is open and a region is selected, refresh its view
            if (!roll.classList.contains('hidden') && selectedRegion.trackId) {
                const track = tracks.find(t => t.id === selectedRegion.trackId);
                if (track) {
                    const region = track.regions.find(r => r.id === selectedRegion.regionId);
                    if (region) {
                        openPianoRoll(track);
                        return;
                    }
                }
                // If track or region was deleted in the undo step, close the editor
                closePianoRoll(); 
            }
        }

        function undo() {
            if (undoStack.length === 0) return;
            redoStack.push(JSON.parse(JSON.stringify(tracks)));
            tracks = undoStack.pop();
            renderTracks();
            refreshPianoRoll();
        }

        function redo() {
            if (redoStack.length === 0) return;
            undoStack.push(JSON.parse(JSON.stringify(tracks)));
            tracks = redoStack.pop();
            renderTracks();
            refreshPianoRoll();
        }

        function toggleLoopLibrary() {
            loopLibOpen = !loopLibOpen;
            const lib = document.getElementById('loopLibrary');
            const title = document.getElementById('loopLibTitle');
            const content = document.getElementById('loopLibContent');
            if (loopLibOpen) {
                lib.classList.replace('w-12', 'w-48');
                title.classList.remove('hidden');
                content.classList.remove('hidden');
                content.classList.add('flex');
            } else {
                lib.classList.replace('w-48', 'w-12');
                title.classList.add('hidden');
                content.classList.add('hidden');
                content.classList.remove('flex');
            }
        }

        // Web Audio Setup via Tone.js
        let synthClick, kickSynth, snareSynth, hihatSynth, crashSynth, pianoSynth, drumSampler;
        let stringSynth, brassSynth, woodwindSynth;
        let metroVolNode;
        
        async function initAudio() {
            await Tone.start();
            if(!synthClick) {
                // Route metronome to a dedicated volume node for instant muting
                metroVolNode = new Tone.Volume(document.getElementById('metroVol').value).toDestination();
                if (!metronomeEnabled) metroVolNode.mute = true;

                // Woodblock-style click
                synthClick = new Tone.MembraneSynth({
                    pitchDecay: 0.01,
                    octaves: 2,
                    oscillator: { type: "square" },
                    envelope: { attack: 0.001, decay: 0.1, sustain: 0, release: 0.01 }
                }).connect(metroVolNode);
                
                pianoSynth = new Tone.PolySynth(Tone.Synth).toDestination();
                
                // Upgraded Drum Synthesizers for more realistic punch and tone
                kickSynth = new Tone.MembraneSynth({
                    pitchDecay: 0.05,
                    octaves: 4,
                    oscillator: { type: "sine" },
                    envelope: { attack: 0.001, decay: 0.4, sustain: 0.01, release: 1.4 }
                }).toDestination();
                
                snareSynth = new Tone.NoiseSynth({ 
                    noise: { type: "pink" }, // Pink noise mimics a snare wire rattle better
                    envelope: { attack: 0.001, decay: 0.2, sustain: 0, release: 0.2 } 
                }).toDestination();
                
                hihatSynth = new Tone.MetalSynth({ 
                    envelope: { attack: 0.001, decay: 0.05, sustain: 0, release: 0.05 }, // Tighter hat
                    harmonicity: 5.1, modulationIndex: 32, resonance: 4000, octaves: 1.5, volume: 5 
                }).toDestination();
                
                crashSynth = new Tone.MetalSynth({ 
                    envelope: { attack: 0.001, decay: 1.5, sustain: 0, release: 0.5 }, 
                    harmonicity: 5.1, modulationIndex: 64, resonance: 2000, octaves: 1.5 
                }).toDestination();
                
                stringSynth = new Tone.PolySynth(Tone.Synth, { oscillator: { type: "sawtooth" }, envelope: { attack: 0.1, decay: 0.2, sustain: 0.8, release: 0.5 } }).toDestination();
                brassSynth = new Tone.PolySynth(Tone.Synth, { oscillator: { type: "square" }, envelope: { attack: 0.05, decay: 0.1, sustain: 0.6, release: 0.2 } }).toDestination();
                woodwindSynth = new Tone.PolySynth(Tone.Synth, { oscillator: { type: "triangle" }, envelope: { attack: 0.05, decay: 0.1, sustain: 0.8, release: 0.3 } }).toDestination();

                // Custom Acoustic Drum Sampler loading .wav files
                drumSampler = new Tone.Sampler({
                    urls: {
                        "C1": "kick_1.wav",
                        "D1": "snare_1.wav",
                        "F#1": "hat_1.wav"
                    },
                    baseUrl: "https://s3-us-west-2.amazonaws.com/s.cdpn.io/1202/"
                }).toDestination();

                Tone.Transport.bpm.value = tempo;
                Tone.Transport.timeSignature = [timeSigTop, timeSigBottom];
            }
        }

        // Init Setup
        window.onload = () => {
            addTrack('Keyboard (MIDI)');
            updateRulerMode('bars');
            setupMidi();
            updateZoomCSS();
            setupPlayheadDrag();
            
            const metroBtn = document.getElementById('metroBtn');
            if (metronomeEnabled) {
                metroBtn.classList.remove('bg-gray-700', 'text-gray-400', 'hover:bg-gray-600');
                metroBtn.classList.add('bg-blue-600', 'text-white', 'hover:bg-blue-500');
            } else {
                metroBtn.classList.remove('bg-blue-600', 'text-white', 'hover:bg-blue-500');
                metroBtn.classList.add('bg-gray-700', 'text-gray-400', 'hover:bg-gray-600');
            }
            
            // Show custom welcome modal
            document.getElementById('msgTitle').innerText = "Welcome to BonTrack. Get ready to Jam";
            showMessage("Connect your MIDI keyboard or drop a drum loop to start making music!");
        };

        function updateTempo(newTempo) {
            tempo = parseInt(newTempo);
            document.getElementById('tempoDisplay').value = tempo;
            if (Tone.Transport) {
                let toneBpm = tempo;
                // Scale internal Tone.js BPM to ensure user tempo equals the main beat
                if (timeSigBottom === 8 && timeSigTop % 3 === 0) {
                    toneBpm = tempo * 1.5; // Dotted crotchet beat
                } else if (timeSigBottom === 8) {
                    toneBpm = tempo * 0.5; // Quaver beat
                }
                Tone.Transport.bpm.value = toneBpm;
            }
            updateRulerMode(rulerMode); // Rescale visual grid if in time mode
        }

        async function previewLoop(styleName) {
            await initAudio();
            const now = Tone.now();
            const pattern = DRUM_PATTERNS[styleName];
            if(!pattern) return;
            
            const beatSecs = 60 / tempo;
            
            // Helper to play notes with their dynamic velocity mapped from the new pattern structure
            const playStep = (instrument, note, duration, stepData) => {
                const step = Array.isArray(stepData) ? stepData[0] : stepData;
                const vel = Array.isArray(stepData) ? stepData[1] : 1;
                instrument.triggerAttackRelease(note, duration, now + step * 0.25 * beatSecs, vel);
            };
            
            const playNoiseStep = (instrument, duration, stepData) => {
                const step = Array.isArray(stepData) ? stepData[0] : stepData;
                const vel = Array.isArray(stepData) ? stepData[1] : 1;
                instrument.triggerAttackRelease(duration, now + step * 0.25 * beatSecs, vel);
            };
            
            if (pattern.kitType === 'acoustic' && drumSampler && drumSampler.loaded) {
                if (pattern.k) pattern.k.forEach(s => playStep(drumSampler, "C1", "8n", s));
                if (pattern.s) pattern.s.forEach(s => playStep(drumSampler, "D1", "8n", s));
                if (pattern.h) pattern.h.forEach(s => playStep(drumSampler, "F#1", "8n", s));
            } else if (pattern.kitType === 'synth') {
                if (pattern.k) pattern.k.forEach(s => playStep(kickSynth, "C1", "8n", s));
                if (pattern.s) pattern.s.forEach(s => playNoiseStep(snareSynth, "8n", s));
                if (pattern.h) pattern.h.forEach(s => playNoiseStep(hihatSynth, "8n", s));
            }
        }

        // Track Management
        function addTrack(defaultName = null) {
            if (tracks.length >= 12) {
                showMessage("Maximum of 12 tracks reached.");
                return;
            }

            saveState();
            const id = Date.now();
            const color = defaultColors[tracks.length % defaultColors.length];
            const name = defaultName || `Track ${tracks.length + 1}`;
            
            tracks.push({ 
                id, 
                name, 
                color, 
                volume: 80, 
                muted: false, 
                armed: tracks.length === 0, // Arm the first track by default
                type: 'midi', 
                category: 'Keyboards',
                instrument: 'Piano',
                regions: []
            });
            renderTracks();
        }

        function deleteTrack(id) {
            saveState();
            tracks = tracks.filter(t => t.id !== id);
            renderTracks();
            if(tracks.length === 0) closePianoRoll();
        }

        function toggleMute(id) {
            const track = tracks.find(t => t.id === id);
            if(track) track.muted = !track.muted;
            renderTracks();
        }

        function toggleArm(id) {
            const track = tracks.find(t => t.id === id);
            if(track) track.armed = !track.armed;
            renderTracks();
        }

        // Rendering
        function renderTracks() {
            const headers = document.getElementById('trackHeaders');
            const lanes = document.getElementById('trackLanes');
            headers.innerHTML = '';
            lanes.innerHTML = '';

            tracks.forEach((track, index) => {
                // Header
                const header = document.createElement('div');
                header.className = `p-3 border-b border-gray-700 bg-gray-800 transition`;
                header.style.borderLeft = `4px solid ${track.color}`;
                
                // Construct category options
                let catOptions = Object.keys(instrumentCategories).map(cat => 
                    `<option value="${cat}" ${track.category === cat ? 'selected' : ''}>${cat}</option>`
                ).join('');

                // Construct specific instrument options based on current category
                let instOptions = instrumentCategories[track.category].map(inst => 
                    `<option value="${inst}" ${track.instrument === inst ? 'selected' : ''}>${inst}</option>`
                ).join('');

                header.innerHTML = `
                    <div class="flex justify-between items-center mb-2">
                        <input type="text" value="${track.name}" class="bg-transparent text-sm font-semibold w-24 focus:outline-none focus:border-b border-gray-500" onchange="updateTrackName(${track.id}, this.value)">
                        <div class="flex gap-1">
                            <button onclick="toggleArm(${track.id})" class="w-6 h-6 rounded ${track.armed ? 'bg-red-600 text-white shadow-[0_0_8px_rgba(220,38,38,0.8)]' : 'bg-gray-700 text-gray-400'} text-[10px] flex items-center justify-center shadow transition-all" title="Arm for Recording"><i class="fas fa-circle"></i></button>
                            <button onclick="toggleMute(${track.id})" class="w-6 h-6 rounded ${track.muted ? 'bg-red-500 text-white' : 'bg-gray-700 text-gray-400'} text-xs flex items-center justify-center shadow" title="Mute Track"><i class="fas fa-volume-mute"></i></button>
                            <button onclick="deleteTrack(${track.id})" class="w-6 h-6 rounded bg-gray-700 hover:bg-red-600 text-gray-400 hover:text-white text-xs flex items-center justify-center shadow" title="Delete Track"><i class="fas fa-trash"></i></button>
                        </div>
                    </div>
                    <div class="flex items-center justify-between text-[10px] text-gray-400 mb-2 gap-1">
                        <select class="bg-gray-900 border border-gray-700 rounded p-1 outline-none w-14" onchange="updateTrackType(${track.id}, this.value)">
                            <option value="midi" ${track.type === 'midi' ? 'selected' : ''}>MIDI</option>
                            <option value="mic" ${track.type === 'mic' ? 'selected' : ''}>MIC</option>
                        </select>
                        <div class="flex flex-col gap-1 w-24">
                            <select class="bg-gray-900 border border-gray-700 rounded p-1 outline-none w-full" onchange="updateTrackCategory(${track.id}, this.value)">
                                ${catOptions}
                            </select>
                            <select id="instSelect_${track.id}" class="bg-gray-900 border border-gray-700 rounded p-1 outline-none w-full" onchange="updateTrackInstrument(${track.id}, this.value)">
                                ${instOptions}
                            </select>
                        </div>
                    </div>
                    <div class="flex items-center gap-2">
                        <i class="fas fa-volume-down text-xs text-gray-500"></i>
                        <input type="range" min="0" max="100" value="${track.volume}" class="flex-1" onchange="updateTrackVolume(${track.id}, this.value)">
                    </div>
                `;
                headers.appendChild(header);

                // Lane
                const lane = document.createElement('div');
                lane.className = 'h-[110px] track-lane cursor-text relative';
                lane.onclick = (e) => {
                    if (e.target === lane) {
                        selectedRegion = { trackId: null, regionId: null };
                        renderTracks();
                        closePianoRoll();
                    }
                };
                
                // Set up Drag and Drop functionality
                lane.ondragover = allowDrop;
                lane.ondrop = (e) => dropLoop(e, track);
                
                // Draw existing regions from the track state
                if (track.regions) {
                    track.regions.forEach(r => {
                        createRegion(lane, r.name, r.color, r.left, r.width, track, r.id);
                    });
                }

                lanes.appendChild(lane);
            });
        }

        // Drag and Drop Logic
        let draggedLoop = null;

        function dragLoop(e, name, color) {
            draggedLoop = { name, color };
            e.dataTransfer.setData('text/plain', name);
        }

        function allowDrop(e) {
            e.preventDefault();
            e.dataTransfer.dropEffect = 'copy';
        }
        
        function openTimeSigModal() {
            document.getElementById('tsTop').value = timeSigTop;
            document.getElementById('tsBottom').value = timeSigBottom;
            document.getElementById('timeSigModal').style.display = 'flex';
        }
        
        function closeTimeSigModal() {
            document.getElementById('timeSigModal').style.display = 'none';
        }
        
        function applyTimeSignature() {
            timeSigTop = parseInt(document.getElementById('tsTop').value);
            timeSigBottom = parseInt(document.getElementById('tsBottom').value);
            document.getElementById('timeSigDisplay').innerText = `${timeSigTop}/${timeSigBottom}`;
            
            if (Tone.Transport) {
                Tone.Transport.timeSignature = [timeSigTop, timeSigBottom];
            }
            
            // Auto-select the correct musical note for the metronome based on time signature
            const beatOpt = document.getElementById('beatOption');
            if (timeSigBottom === 8 && timeSigTop % 3 === 0) {
                beatOpt.value = "4n.";
                beatOpt.innerText = "♩. (Beat)";
            } else if (timeSigBottom === 8) {
                beatOpt.value = "8n";
                beatOpt.innerText = "♪ (Beat)";
            } else {
                beatOpt.value = "4n";
                beatOpt.innerText = "♩ (Beat)";
            }
            document.getElementById('metroSub').value = beatOpt.value;
            
            updateTempo(document.getElementById('tempoDisplay').value); // Trigger sync
            closeTimeSigModal();
            showMessage(`Time signature updated to ${timeSigTop}/${timeSigBottom}`);
            setTimeout(() => closeModal(), 1500);
        }

        function dropLoop(e, track) {
            e.preventDefault();
            if (!draggedLoop) return;

            const lane = e.currentTarget;
            const rect = lane.getBoundingClientRect();
            
            // Force snap to beat 1 of bar 1 (0px) or closest bar
            let rawX = (e.clientX - rect.left + lane.parentElement.scrollLeft) / zoom;
            const barWidth = getBarWidth();
            let snappedBaseX = Math.round(rawX / barWidth) * barWidth;
            
            // If dropped near the start, snap to absolute 0 (Beat 1 Bar 1)
            if (snappedBaseX < (barWidth / 2)) snappedBaseX = 0;
            
            // Auto-assign track as a Drum track, choose correct synth/acoustic kit based on name
            track.category = 'Percussion';
            track.instrument = draggedLoop.name.includes('Synth') ? 'Synth Drums' : 'Acoustic Drums';
            
            saveState();
            if (!track.regions) track.regions = [];
            track.regions.push({
                id: Date.now(),
                name: draggedLoop.name,
                color: draggedLoop.color || track.color,
                left: snappedBaseX,
                width: barWidth
            });
            
            draggedLoop = null;
            renderTracks();
        }
        
        // Track Property Updaters
        function updateTrackName(id, val) { const t = tracks.find(t=>t.id===id); if(t) t.name = val; }
        function updateTrackType(id, val) { const t = tracks.find(t=>t.id===id); if(t) t.type = val; }
        function updateTrackCategory(id, val) { 
            const t = tracks.find(t=>t.id===id); 
            if(t) {
                t.category = val;
                t.instrument = instrumentCategories[val][0]; // default to first instrument in new category
                renderTracks();
            } 
        }
        function updateTrackInstrument(id, val) { const t = tracks.find(t=>t.id===id); if(t) t.instrument = val; }
        function updateTrackVolume(id, val) { const t = tracks.find(t=>t.id===id); if(t) t.volume = val; }

        function applyQuantize(resolutionBeats = 0.25) {
            document.getElementById('quantizeMenu').classList.add('hidden');
            if (!selectedRegion.trackId || !selectedRegion.regionId) {
                showMessage("Please select a recorded MIDI region to quantize.");
                return;
            }
            
            const track = tracks.find(t => t.id === selectedRegion.trackId);
            if (!track || !track.regions) return;
            
            const region = track.regions.find(r => r.id === selectedRegion.regionId);
            if (!region || !region.notes) {
                showMessage("Quantization can only be applied to recorded MIDI regions.");
                return;
            }

            saveState();
            
            let notesChanged = 0;
            region.notes.forEach(note => {
                // If specific notes are selected, only quantize those. If none selected, quantize all.
                if (selectedNoteIds.size === 0 || selectedNoteIds.has(note.id)) {
                    let newStart = Math.round(note.startBeat / resolutionBeats) * resolutionBeats;
                    if (note.startBeat !== newStart) {
                        note.startBeat = newStart;
                        notesChanged++;
                    }
                }
            });
            
            renderTracks();
            
            // If piano roll is currently open, refresh it to show the snapped notes
            const roll = document.getElementById('pianoRoll');
            if (!roll.classList.contains('hidden')) {
                openPianoRoll(track);
            }
            
            if (notesChanged > 0) {
                setTimeout(() => closeModal(), 1500); // Auto close success message
                showMessage(`Quantized ${notesChanged} notes successfully!`);
            } else {
                setTimeout(() => closeModal(), 1500);
                showMessage("Notes were already in time!");
            }
        }

        function createRegion(lane, name, color, baseLeft, baseWidth, track, regionId) {
            const region = document.createElement('div');
            region.className = 'audio-region group';
            region.style.backgroundColor = color;
            // Use CSS calc to maintain precise scaling with the CSS variable --zoom
            region.style.left = `calc(${baseLeft}px * var(--zoom))`;
            region.style.width = `calc(${baseWidth}px * var(--zoom))`;
            
            // Generate Mini Notes Display for recorded MIDI data
            const rState = track.regions ? track.regions.find(reg => reg.id === regionId) : null;
            let miniNotesHTML = '';
            if (rState && rState.notes && rState.notes.length > 0) {
                const originalDurationBeats = (rState.originalWidth / 100) * 4;
                let minNote = Math.min(...rState.notes.map(n => n.note));
                let maxNote = Math.max(...rState.notes.map(n => n.note));
                if(maxNote === minNote) { minNote -= 5; maxNote += 5; } // Buffer if only 1 note played
                
                // Map the notes for a single loop instance
                let singleLoopHTML = rState.notes.map(n => {
                    const leftPercent = (n.startBeat / originalDurationBeats) * 100;
                    const durationBeats = n.duration * (tempo / 60);
                    const widthPercent = (durationBeats / originalDurationBeats) * 100;
                    const topPercent = 90 - (((n.note - minNote) / (maxNote - minNote)) * 80); 
                    return `<div style="position: absolute; left: ${leftPercent}%; width: ${widthPercent}%; top: ${topPercent}%; height: 3px; background-color: rgba(255,255,255,0.9); border-radius: 1px; box-shadow: 0 0 2px rgba(0,0,0,0.5);"></div>`;
                }).join('');
                
                // Tile the sequence visually if the region has been looped/dragged out
                let repeats = Math.ceil(baseWidth / rState.originalWidth);
                let loopsHTML = '';
                for(let i = 0; i < repeats; i++) {
                    loopsHTML += `<div style="position: absolute; left: calc(${i * rState.originalWidth}px * var(--zoom)); width: calc(${rState.originalWidth}px * var(--zoom)); height: 100%; border-right: 1px dashed rgba(255,255,255,0.2);">${singleLoopHTML}</div>`;
                }
                
                miniNotesHTML = `<div class="absolute inset-0 pointer-events-none overflow-hidden" style="width: 100%; height: 100%; opacity: 0.85;">${loopsHTML}</div>`;
            }

            region.innerHTML = `
                ${miniNotesHTML}
                <span class="text-white font-bold drop-shadow-md truncate pl-2 pr-5 pointer-events-none relative z-10">${name}</span>
                <div class="loop-handle opacity-0 group-hover:opacity-100 transition-opacity" title="Drag to Loop">
                    <i class="fas fa-redo text-[10px] text-white pointer-events-none"></i>
                </div>
            `;
            
            // Highlight if selected
            if (selectedRegion.regionId === regionId) {
                region.style.boxShadow = '0 0 0 2px #fff, inset 0 0 0 1px rgba(255,255,255,0.3)';
                region.style.zIndex = '20';
            } else {
                region.style.boxShadow = 'inset 0 0 0 1px rgba(255,255,255,0.3)';
                region.style.zIndex = '1';
            }
            
            // Allow moving the region (snapping to 32nd notes)
            region.onmousedown = (e) => {
                if(e.target.classList.contains('loop-handle') || e.target.closest('.loop-handle')) return;
                e.stopPropagation();
                
                const startX = e.clientX;
                const startLeft = baseLeft;
                
                const onMouseMove = (moveEvent) => {
                    const diffX = (moveEvent.clientX - startX) / zoom;
                    const snapPx = rulerMode === 'time' ? ((tempo / 60) * 25) / 4 : (getBeatWidth() / 2); // Snap to half-beats (8ths)
                    let newLeft = Math.max(0, Math.round((startLeft + diffX) / snapPx) * snapPx);
                    region.style.left = `calc(${newLeft}px * var(--zoom))`;
                    baseLeft = newLeft; 
                };
                
                const onMouseUp = () => {
                    document.removeEventListener('mousemove', onMouseMove);
                    document.removeEventListener('mouseup', onMouseUp);
                    // Sync to track state
                    if (track.regions) {
                        const r = track.regions.find(reg => reg.id === regionId);
                        if (r && r.left !== baseLeft) {
                            saveState();
                            r.left = baseLeft;
                        }
                    }
                };
                
                document.addEventListener('mousemove', onMouseMove);
                document.addEventListener('mouseup', onMouseUp);
            };

            region.onclick = (e) => {
                e.stopPropagation();
                selectedRegion = { trackId: track.id, regionId: regionId };
                renderTracks();
            };

            region.ondblclick = (e) => {
                e.stopPropagation();
                selectedRegion = { trackId: track.id, regionId: regionId };
                renderTracks();
                openPianoRoll(track);
            };

            const handle = region.querySelector('.loop-handle');
            handle.onmousedown = (e) => {
                e.stopPropagation();
                const startX = e.clientX;
                const startWidth = baseWidth;
                let currentNewWidth = baseWidth;
                
                const onMouseMove = (moveEvent) => {
                    const diffX = (moveEvent.clientX - startX) / zoom;
                    const snapPx = rulerMode === 'time' ? ((tempo / 60) * 25) : getBarWidth(); 
                    currentNewWidth = Math.max(snapPx, Math.round((startWidth + diffX) / snapPx) * snapPx);
                    region.style.width = `calc(${currentNewWidth}px * var(--zoom))`;
                };
                
                const onMouseUp = () => {
                    document.removeEventListener('mousemove', onMouseMove);
                    document.removeEventListener('mouseup', onMouseUp);
                    if (track.regions) {
                        const r = track.regions.find(reg => reg.id === regionId);
                        if (r && r.width !== currentNewWidth) {
                            saveState();
                            r.width = currentNewWidth;
                        }
                    }
                    baseWidth = currentNewWidth; // Save new snapped width for future zooming
                    renderTracks(); // Redraw track to update tiled mini-notes if looped
                };
                
                document.addEventListener('mousemove', onMouseMove);
                document.addEventListener('mouseup', onMouseUp);
            };

            lane.appendChild(region);
        }

        // Timeline & Playback
        function setupTimeline() {
            const ruler = document.getElementById('timelineRuler');
            const playhead = document.getElementById('playhead');
            ruler.innerHTML = '';
            if (playhead) ruler.appendChild(playhead);

            if (rulerMode === 'bars') {
                const barWidth = getBarWidth();
                for(let i=1; i<=100; i++) {
                    const bar = document.createElement('div');
                    bar.style.position = 'absolute';
                    bar.style.left = `calc(${i * barWidth}px * var(--zoom))`;
                    bar.innerText = i+1;
                    bar.style.paddingLeft = '4px';
                    ruler.appendChild(bar);
                }
            } else {
                const pxPerSec = (tempo / 60) * 25;
                for(let i=1; i<=600; i++) { // Max 10 mins visually
                    if (i * pxPerSec > 10000) break; 
                    const secMark = document.createElement('div');
                    secMark.style.position = 'absolute';
                    secMark.style.left = `calc(${i * pxPerSec}px * var(--zoom))`;
                    let mins = Math.floor(i / 60);
                    let secs = i % 60;
                    secMark.innerText = `${mins}:${secs.toString().padStart(2, '0')}`;
                    secMark.style.paddingLeft = '4px';
                    ruler.appendChild(secMark);
                }
            }
        }

        function setupPlayheadDrag() {
            const ruler = document.getElementById('timelineRuler');
            let isDragging = false;
            
            ruler.addEventListener('mousedown', (e) => {
                isDragging = true;
                movePlayheadToMouse(e);
            });
            window.addEventListener('mousemove', (e) => {
                if(isDragging) movePlayheadToMouse(e);
            });
            window.addEventListener('mouseup', () => {
                isDragging = false;
            });
            
            function movePlayheadToMouse(e) {
                const rect = ruler.getBoundingClientRect();
                const scrollLeft = document.getElementById('trackLanes').scrollLeft;
                let rawX = (e.clientX - rect.left + scrollLeft) / zoom;
                
                const snapPx = rulerMode === 'time' ? ((tempo / 60) * 25) / 4 : getBeatWidth();
                rawX = Math.max(0, Math.round(rawX / snapPx) * snapPx);
                playheadPos = rawX;
                Tone.Transport.seconds = (playheadPos / 25) / (tempo / 60);
                updatePlayheadUI();
                
                // Format time display correctly on manual seek
                let totalSeconds = Tone.Transport.seconds;
                let mins = Math.floor(totalSeconds / 60);
                let secs = Math.floor(totalSeconds % 60);
                let ms = Math.floor((totalSeconds % 1) * 100);
                document.getElementById('timeDisplay').innerText = `${mins.toString().padStart(2, '0')}:${secs.toString().padStart(2, '0')}:${ms.toString().padStart(2, '0')}`;
            }
        }

        function updatePlayhead() {
            if (isPlaying || isRecording) {
                // 1 bar = 4 beats = 100px. So 1 beat = 25px.
                playheadPos = (Tone.Transport.seconds * (tempo / 60)) * 25; 
                updatePlayheadUI();
                animationFrame = requestAnimationFrame(updatePlayhead);
            }
        }

        function updatePlayheadUI() {
            const ph = document.getElementById('playhead');
            if (ph) ph.style.left = `calc(${playheadPos}px * var(--zoom))`;
            
            let totalSeconds = (playheadPos / 25) / (tempo / 60);
            if (isNaN(totalSeconds) || totalSeconds < 0) totalSeconds = 0;
            let mins = Math.floor(totalSeconds / 60);
            let secs = Math.floor(totalSeconds % 60);
            let ms = Math.floor((totalSeconds % 1) * 100);
            document.getElementById('timeDisplay').innerText = `${mins.toString().padStart(2, '0')}:${secs.toString().padStart(2, '0')}:${ms.toString().padStart(2, '0')}`;
        }

        function toggleMetronome() {
            metronomeEnabled = !metronomeEnabled;
            const btn = document.getElementById('metroBtn');
            if(metronomeEnabled) {
                btn.classList.remove('bg-gray-700', 'text-gray-400', 'hover:bg-gray-600');
                btn.classList.add('bg-blue-600', 'text-white', 'hover:bg-blue-500');
                if (metroVolNode) metroVolNode.mute = false;
            } else {
                btn.classList.remove('bg-blue-600', 'text-white', 'hover:bg-blue-500');
                btn.classList.add('bg-gray-700', 'text-gray-400', 'hover:bg-gray-600');
                if (metroVolNode) metroVolNode.mute = true;
            }
        }

        function updateMetroVol(val) {
            if (metroVolNode) {
                metroVolNode.volume.value = parseFloat(val);
            }
        }

        function scheduleRegions() {
            Tone.Transport.cancel(0); // Clear previously scheduled events
            
            const subElem = document.getElementById('metroSub');
            const repeatInterval = subElem ? subElem.value : "4n";
            const ppq = Tone.Transport.PPQ;
            const barTicks = Math.round(timeSigTop * (4 / timeSigBottom) * ppq);
            
            // Determine how many ticks make up one main beat for the active time signature
            let mainBeatTicks = ppq; // Default: crotchet / quarter note (4n)
            if (timeSigBottom === 8 && timeSigTop % 3 === 0) {
                mainBeatTicks = Math.round(ppq * 1.5); // Dotted crotchet (4n.) for 6/8, 9/8, 12/8
            } else if (timeSigBottom === 8) {
                mainBeatTicks = Math.round(ppq * 0.5); // Quaver (8n)
            } else if (timeSigBottom === 2) {
                mainBeatTicks = ppq * 2; // Minim (2n)
            }
            
            Tone.Transport.scheduleRepeat((time) => {
                if (metronomeEnabled) {
                    const currentTick = Math.round(Tone.Transport.getTicksAtTime(time));
                    const tickInBar = ((currentTick % barTicks) + barTicks) % barTicks;
                    
                    // Identify Beat 1 (downbeat) vs. other main beats of the bar
                    const isDownbeat = tickInBar <= 2 || Math.abs(tickInBar - barTicks) <= 2;
                    const remBeat = tickInBar % mainBeatTicks;
                    const isMainBeat = remBeat <= 2 || Math.abs(remBeat - mainBeatTicks) <= 2;
                    
                    let pitch = "E5"; // Subtle lowest pitch for subdivisions
                    let vol = 0.35;
                    if (isDownbeat) {
                        pitch = "C6"; // High pitch accent on Beat 1
                        vol = 1.0;
                    } else if (isMainBeat) {
                        pitch = "G5"; // Lower pitch for the other main beats of the bar
                        vol = 0.7;
                    }
                    
                    synthClick.triggerAttackRelease(pitch, "32n", time, vol);
                }
            }, repeatInterval, "0");

            // Schedule all active regions
            tracks.forEach(track => {
                if (track.muted || !track.regions) return;
                
                track.regions.forEach(r => {
                    const startBeat = (r.left / 100) * 4; // Convert px to Beats
                    const durationBeats = (r.width / 100) * 4; 
                    
                    if (r.notes) {
                        // It's a recorded MIDI region
                        const loopDurationBeats = (r.originalWidth / 100) * 4;
                        for (let beatOffset = 0; beatOffset < durationBeats; beatOffset += loopDurationBeats) {
                            r.notes.forEach(n => {
                                let eventBeat = startBeat + beatOffset + n.startBeat;
                                if (eventBeat < startBeat + durationBeats) {
                                    Tone.Transport.schedule((time) => {
                                        if (track.category === 'Percussion') {
                                            if (track.instrument === 'Synth Drums' || track.instrument === 'Electric Kit') {
                                                // General MIDI drum mapping to Synths (36=Kick, 38=Snare, 42=HiHat, 49=Crash)
                                                if (n.note === 36 || n.note === 24) kickSynth.triggerAttackRelease("C1", n.duration, time, n.velocity / 127);
                                                else if (n.note === 38 || n.note === 26) snareSynth.triggerAttackRelease(n.duration, time, n.velocity / 127);
                                                else if (n.note === 42 || n.note === 30) hihatSynth.triggerAttackRelease(n.duration, time, n.velocity / 127);
                                                else if (n.note === 49) crashSynth.triggerAttackRelease(n.duration, time, n.velocity / 127);
                                            } else if (drumSampler && drumSampler.loaded) {
                                                const noteName = Tone.Frequency(n.note, "midi").toNote();
                                                drumSampler.triggerAttackRelease(noteName, n.duration, time, n.velocity / 127);
                                            }
                                        } else {
                                            const freq = Tone.Frequency(n.note, "midi").toFrequency();
                                            let activeSynth = pianoSynth;
                                            if (track.category === 'Strings') activeSynth = stringSynth;
                                            else if (track.category === 'Brass') activeSynth = brassSynth;
                                            else if (track.category === 'Woodwinds') activeSynth = woodwindSynth;
                                            
                                            activeSynth.triggerAttackRelease(freq, n.duration, time, n.velocity / 127);
                                        }
                                    }, eventBeat * (60 / tempo));
                                }
                            });
                        }
                    } else {
                        // It's a drum loop
                        const pattern = DRUM_PATTERNS[r.name];
                        if (!pattern) return; // Only process known drum patterns for now
                        
                        // Helper to schedule dynamic velocity notes
                        const scheduleStep = (instrument, note, duration, stepData, beatOffset) => {
                            const step = Array.isArray(stepData) ? stepData[0] : stepData;
                            const vel = Array.isArray(stepData) ? stepData[1] : 1;
                            let eventBeat = startBeat + beatOffset + (step * 0.25);
                            if(eventBeat < startBeat + durationBeats) {
                                Tone.Transport.schedule((time) => {
                                    if (note) instrument.triggerAttackRelease(note, duration, time, vel);
                                    else instrument.triggerAttackRelease(duration, time, vel);
                                }, eventBeat * (60 / tempo));
                            }
                        };
                        
                        // Repeat the pattern over the dragged width of the loop
                        for (let beatOffset = 0; beatOffset < durationBeats; beatOffset += 4) {
                            if (pattern.kitType === 'acoustic' && drumSampler && drumSampler.loaded) {
                                if (pattern.k) pattern.k.forEach(s => scheduleStep(drumSampler, "C1", "8n", s, beatOffset));
                                if (pattern.s) pattern.s.forEach(s => scheduleStep(drumSampler, "D1", "8n", s, beatOffset));
                                if (pattern.h) pattern.h.forEach(s => scheduleStep(drumSampler, "F#1", "8n", s, beatOffset));
                            } else if (pattern.kitType === 'synth') {
                                if (pattern.k) pattern.k.forEach(s => scheduleStep(kickSynth, "C1", "8n", s, beatOffset));
                                if (pattern.s) pattern.s.forEach(s => scheduleStep(snareSynth, null, "8n", s, beatOffset));
                                if (pattern.h) pattern.h.forEach(s => scheduleStep(hihatSynth, null, "8n", s, beatOffset));
                            }
                        }
                    }
                });
            });
        }

        async function togglePlay() {
            await initAudio();
            isPlaying = !isPlaying;
            const btn = document.getElementById('playBtn');
            if (isPlaying) {
                btn.innerHTML = '<i class="fas fa-pause text-white text-xl"></i>';
                btn.classList.replace('bg-green-500', 'bg-yellow-500');
                btn.classList.replace('hover:bg-green-400', 'hover:bg-yellow-400');
                btn.style.boxShadow = '0 0 15px rgba(234,179,8,0.4)';
                
                scheduleRegions();
                Tone.Transport.seconds = (playheadPos / 25) / (tempo / 60);
                Tone.Transport.start();
                
                animationFrame = requestAnimationFrame(updatePlayhead);
            } else {
                btn.innerHTML = '<i class="fas fa-play text-white text-xl"></i>';
                btn.classList.replace('bg-yellow-500', 'bg-green-500');
                btn.classList.replace('hover:bg-yellow-400', 'hover:bg-green-400');
                btn.style.boxShadow = '0 0 15px rgba(34,197,94,0.4)';
                
                Tone.Transport.pause();
                cancelAnimationFrame(animationFrame);
            }
        }

        function stop() {
            if (typeof recordTimeoutId !== 'undefined') clearTimeout(recordTimeoutId);
            isPlaying = false;
            
            if (isRecording) {
                finalizeRecording();
            }
            
            isRecording = false;
            playheadPos = 0;
            Tone.Transport.stop();
            Tone.Transport.seconds = 0;
            
            const btn = document.getElementById('playBtn');
            btn.innerHTML = '<i class="fas fa-play text-white text-xl"></i>';
            btn.className = "w-14 h-14 rounded-full bg-green-500 hover:bg-green-400 flex items-center justify-center transition shadow-[0_0_15px_rgba(34,197,94,0.4)]";
            
            cancelAnimationFrame(animationFrame);

            const recBtn = document.getElementById('recordBtn');
            recBtn.className = "w-10 h-10 rounded-full bg-gray-700 hover:bg-red-900 flex items-center justify-center transition shadow-lg ml-2 border border-red-500";
            
            updatePlayheadUI();
        }

        function rewind() {
            const snapPx = rulerMode === 'time' ? ((tempo / 60) * 25) : getBarWidth();
            playheadPos = Math.max(0, playheadPos - snapPx);
            Tone.Transport.seconds = (playheadPos / 25) / (tempo / 60);
            updatePlayheadUI();
        }

        function fastForward() {
            const snapPx = rulerMode === 'time' ? ((tempo / 60) * 25) : getBarWidth();
            playheadPos += snapPx;
            Tone.Transport.seconds = (playheadPos / 25) / (tempo / 60);
            updatePlayheadUI();
        }

        function fastForward() {
            playheadPos += 100;
            Tone.Transport.seconds = (playheadPos / 25) / (tempo / 60);
            updatePlayheadUI();
        }

        async function toggleRecord() {
            await initAudio();
            
            if(isRecording) {
                // Stopping record
                finalizeRecording();
                isRecording = false;
                const btn = document.getElementById('recordBtn');
                btn.classList.remove('bg-red-600', 'animate-pulse');
                if(isPlaying) togglePlay();
            } else {
                // Starting record
                isRecording = true;
                const btn = document.getElementById('recordBtn');
                btn.classList.add('bg-red-600', 'animate-pulse');
                
                let clicksForCountIn = timeSigTop;
                let beatSecs = 60 / tempo;
                
                // Calculate correct number of count-in clicks for compound time
                if (timeSigBottom === 8 && timeSigTop % 3 === 0) {
                    clicksForCountIn = timeSigTop / 3;
                } else if (timeSigBottom === 8) {
                    clicksForCountIn = timeSigTop;
                }
                
                showMessage(`Count in (${clicksForCountIn} beats)...`);
                
                const now = Tone.now();
                
                for (let i = 0; i < clicksForCountIn; i++) {
                    if (metronomeEnabled) {
                        let isDownbeat = (i === 0);
                        let pitch = isDownbeat ? "C6" : "G5";
                        synthClick.triggerAttackRelease(pitch, "32n", now + (i * beatSecs), 1.0);
                    }
                }
                
                // Wait exactly the length of one calculated measure to start recording
                recordTimeoutId = setTimeout(() => {
                    closeModal();
                    
                    if(!isPlaying) {
                        // Snap playhead firmly to the grid before rolling
                        const snapPx = rulerMode === 'time' ? ((tempo / 60) * 25) / 4 : getBeatWidth();
                        playheadPos = Math.round(playheadPos / snapPx) * snapPx;
                        Tone.Transport.seconds = (playheadPos / 25) / (tempo / 60);
                        togglePlay();
                    }
                    
                    recordingStartTime = Tone.Transport.seconds;
                    recordedNotes = [];
                    activeRecording = {};
                }, (timeSigTop * beatSecs) * 1000);
            }
        }
        
        function finalizeRecording() {
            // Close any still-held notes
            const now = Tone.Transport.seconds;
            for (const note in activeRecording) {
                const recData = activeRecording[note];
                const durationSeconds = Math.max(0.05, now - recData.time);
                const rawStartBeat = (recData.time - recordingStartTime) * (tempo / 60);
                recordedNotes.push({
                    id: Date.now() + Math.random(),
                    note: parseInt(note),
                    velocity: recData.velocity, 
                    startBeat: Math.max(0, rawStartBeat), // Snap early notes to beat 0
                    duration: durationSeconds
                });
            }
            activeRecording = {};

            if (recordedNotes.length > 0) {
                const durationSeconds = Tone.Transport.seconds - recordingStartTime;
                const durationBeats = durationSeconds * (tempo / 60);
                
                const barWidth = getBarWidth();
                // Snap width to minimum 1 bar
                const originalWidthPx = Math.max(barWidth, Math.ceil(durationBeats / timeSigTop) * barWidth); 
                const leftPx = (recordingStartTime * (tempo / 60) / 4) * 100; // Left offset keeps quarter note math constant
                
                let newRegionId = null;
                let armedTrack = null;

                saveState();
                tracks.forEach(track => {
                    if (track.armed) {
                        if (!track.regions) track.regions = [];
                        newRegionId = Date.now() + Math.random();
                        track.regions.push({
                            id: newRegionId,
                            name: 'MIDI Rec',
                            color: track.color,
                            left: leftPx,
                            width: originalWidthPx,
                            originalWidth: originalWidthPx,
                            notes: [...recordedNotes]
                        });
                        armedTrack = track;
                    }
                });
                recordedNotes = [];
                
                // Auto-select the newly recorded region so notes show up immediately
                if (newRegionId && armedTrack) {
                    selectedRegion = { trackId: armedTrack.id, regionId: newRegionId };
                    renderTracks();
                    // Piano roll is only opened on double-click
                } else {
                    renderTracks();
                }
            }
        }

        function setupMidi() {
            if (navigator.requestMIDIAccess) {
                navigator.requestMIDIAccess({ sysex: false })
                    .then(onMIDISuccess)
                    .catch(onMIDIFailure);
            } else {
                document.getElementById('midiStatus').innerHTML = '<i class="fas fa-times-circle text-red-500"></i> Web MIDI not supported';
            }
        }

        function onMIDISuccess(midiAccess) {
            const inputs = midiAccess.inputs.values();
            let connected = false;
            for (let input = inputs.next(); input && !input.done; input = inputs.next()) {
                input.value.onmidimessage = handleMidiInput;
                connected = true;
                document.getElementById('midiStatus').innerHTML = `<i class="fas fa-check-circle text-green-400"></i> ${input.value.name}`;
            }
            if (!connected) {
                document.getElementById('midiStatus').innerHTML = '<i class="fas fa-plug text-yellow-400"></i> Waiting for MIDI...';
            }

            midiAccess.onstatechange = (e) => {
                if (e.port.state === 'connected' && e.port.type === 'input') {
                    e.port.onmidimessage = handleMidiInput;
                    document.getElementById('midiStatus').innerHTML = `<i class="fas fa-check-circle text-green-400"></i> ${e.port.name}`;
                } else if (e.port.state === 'disconnected') {
                    document.getElementById('midiStatus').innerHTML = '<i class="fas fa-plug text-yellow-400"></i> Waiting for MIDI...';
                }
            };
        }

        function onMIDIFailure(error) {
            let msg = "MIDI Error";
            if (error.name === 'SecurityError') msg = "MIDI Blocked (Sandbox)";
            document.getElementById('midiStatus').innerHTML = `<span class="text-red-400 cursor-pointer" onclick="alert('MIDI access blocked. Please run this file locally or on a secure host.')"><i class="fas fa-exclamation-triangle"></i> ${msg}</span>`;
            console.warn("MIDI access error:", error);
        }

        function handleMidiInput(event) {
            const [command, note, velocity] = event.data;
            const statusByte = command & 0xF0; // Mask out the MIDI channel so it listens to all 16 channels
            const isNoteOn = statusByte === 144 && velocity > 0;
            const isNoteOff = statusByte === 128 || (statusByte === 144 && velocity === 0);

            if (isNoteOn) {
                // Calibration Logic
                if (midiCalibrationState === 'lowest') {
                    midiLowestNote = note;
                    midiCalibrationState = 'highest';
                    showMessage(`Lowest note detected (MIDI ${note}). Now play the HIGHEST note on your device.`);
                    return;
                } else if (midiCalibrationState === 'highest') {
                    if (note > midiLowestNote) {
                        midiHighestNote = note;
                        midiCalibrationState = 'none';
                        showMessage(`Device Setup complete! Range mapped: MIDI ${midiLowestNote} to ${midiHighestNote}.`);
                    } else {
                        showMessage(`Highest note must be higher than lowest note (${midiLowestNote}). Please play the highest note again.`);
                    }
                    return;
                }
                
                if (isRecording) {
                    activeRecording[note] = { time: Tone.Transport.seconds, velocity: velocity };
                }

                // Normal Playback through synth
                const hasArmedTrack = tracks.some(t => t.armed);
                if(Tone.context.state === 'running' && hasArmedTrack && midiCalibrationState === 'none') {
                    const armedTrack = tracks.find(t => t.armed);
                    if (armedTrack.category === 'Percussion') {
                        if (armedTrack.instrument === 'Synth Drums' || armedTrack.instrument === 'Electric Kit') {
                            if (note === 36 || note === 24) kickSynth.triggerAttack("C1", undefined, velocity / 127);
                            else if (note === 38 || note === 26) snareSynth.triggerAttack(undefined, velocity / 127);
                            else if (note === 42 || note === 30) hihatSynth.triggerAttack(undefined, velocity / 127);
                            else if (note === 49) crashSynth.triggerAttack(undefined, velocity / 127);
                        } else if (drumSampler && drumSampler.loaded) {
                            const noteName = Tone.Frequency(note, "midi").toNote();
                            drumSampler.triggerAttack(noteName, undefined, velocity / 127);
                        }
                    } else if (pianoSynth && stringSynth && brassSynth && woodwindSynth) {
                        const freq = Tone.Frequency(note, "midi").toFrequency();
                        let activeSynth = pianoSynth;
                        if (armedTrack.category === 'Strings') activeSynth = stringSynth;
                        else if (armedTrack.category === 'Brass') activeSynth = brassSynth;
                        else if (armedTrack.category === 'Woodwinds') activeSynth = woodwindSynth;
                        
                        activeSynth.triggerAttack(freq, undefined, velocity / 127);
                    }
                }
            } else if (isNoteOff) {
                if (isRecording && activeRecording[note] !== undefined) {
                    const recData = activeRecording[note];
                    const durationSeconds = Math.max(0.05, Tone.Transport.seconds - recData.time);
                    const rawStartBeat = (recData.time - recordingStartTime) * (tempo / 60); // Beats since recording started
                    
                    recordedNotes.push({
                        id: Date.now() + Math.random(),
                        note: note,
                        velocity: recData.velocity,
                        startBeat: Math.max(0, rawStartBeat), // Snap early notes to beat 0
                        duration: durationSeconds
                    });
                    delete activeRecording[note];
                }
                
                const hasArmedTrack = tracks.some(t => t.armed);
                if(Tone.context.state === 'running' && hasArmedTrack && midiCalibrationState === 'none') {
                    const armedTrack = tracks.find(t => t.armed);
                    if (armedTrack.category === 'Percussion') {
                        if (armedTrack.instrument === 'Synth Drums' || armedTrack.instrument === 'Electric Kit') {
                            if (note === 36 || note === 24) kickSynth.triggerRelease();
                            else if (note === 38 || note === 26) snareSynth.triggerRelease();
                            else if (note === 42 || note === 30) hihatSynth.triggerRelease();
                            else if (note === 49) crashSynth.triggerRelease();
                        } else if (drumSampler && drumSampler.loaded) {
                            const noteName = Tone.Frequency(note, "midi").toNote();
                            drumSampler.triggerRelease(noteName);
                        }
                    } else if (pianoSynth && stringSynth && brassSynth && woodwindSynth) {
                        const freq = Tone.Frequency(note, "midi").toFrequency();
                        let activeSynth = pianoSynth;
                        if (armedTrack.category === 'Strings') activeSynth = stringSynth;
                        else if (armedTrack.category === 'Brass') activeSynth = brassSynth;
                        else if (armedTrack.category === 'Woodwinds') activeSynth = woodwindSynth;
                        
                        activeSynth.triggerRelease(freq);
                    }
                }
            }
        }

        async function startMidiCalibration() {
            await initAudio(); // ensure we have audio context if they haven't interacted yet
            midiCalibrationState = 'lowest';
            showMessage("Device Setup: Please play the LOWEST note on your MIDI keyboard.");
        }

        function startMidiCalibrationFromModal() {
            closeModal();
            startMidiCalibration();
        }

        // Zoom functionality
        function changeZoom(delta) {
            zoom = Math.max(0.5, Math.min(3, zoom + delta));
            updateZoomCSS();
            updatePlayheadUI();
        }

        function changeZoomY(delta) {
            zoomY = Math.max(0.5, Math.min(3, zoomY + delta));
            document.documentElement.style.setProperty('--zoom-y', zoomY);
            refreshPianoRoll(); // Re-render the grid mathematically
        }

        function updateZoomCSS() {
            document.documentElement.style.setProperty('--zoom', zoom);
        }

        // Piano Roll
        function openPianoRoll(track) {
            if (!selectedRegion.regionId) return;
            const region = track.regions.find(r => r.id === selectedRegion.regionId);
            if (!region || !region.notes) return; // Only open for MIDI regions

            const roll = document.getElementById('pianoRoll');
            const isReRender = !roll.classList.contains('hidden') && document.getElementById('editTrackName').innerText.includes(region.name);
            roll.classList.remove('hidden');
            document.getElementById('editTrackName').innerText = `Editing: ${track.name} - ${region.name}`;
            
            const keysContainer = document.getElementById('pianoKeys');
            const grid = document.getElementById('pianoGrid');
            
            const savedScrollTop = grid.scrollTop;
            const savedScrollLeft = grid.scrollLeft;

            keysContainer.innerHTML = '';
            grid.innerHTML = '';
            
            // Hide scrollbar on keys container to match the main grid perfectly
            keysContainer.style.overflowY = 'hidden';

            const notesMap = ['C','C#','D','D#','E','F','F#','G','G#','A','A#','B'];
            // Generate 88 keys (Standard Piano: MIDI 108 down to 21)
            for (let midi = 108; midi >= 21; midi--) {
                const octave = Math.floor(midi / 12) - 1;
                const noteName = notesMap[midi % 12];
                const isBlack = noteName.includes('#');
                
                const k = document.createElement('div');
                k.className = `border-b border-gray-700 flex items-center justify-end pr-1 text-[10px] select-none ${isBlack ? 'bg-gray-900 text-gray-500' : 'bg-gray-200 text-black'}`;
                
                // DRUM MAP / REGULAR MAP
                if (track.category === 'Percussion') {
                    k.innerText = `D${midi}`; // Simple drum mapping visual
                } else {
                    k.innerText = noteName + octave;
                }
                
                k.style.height = `${20 * zoomY}px`;
                k.style.minHeight = `${20 * zoomY}px`;
                keysContainer.appendChild(k);
            }

            const gridContent = document.createElement('div');
            // Calculate width needed based on the furthest note
            let maxBeat = 4;
            region.notes.forEach(n => {
                const endBeat = n.startBeat + (n.duration * (tempo/60));
                if (endBeat > maxBeat) maxBeat = endBeat;
            });
            
            gridContent.style.height = `${(108 - 21 + 1) * 20 * zoomY}px`;
            gridContent.style.width = `calc(${Math.max(16, maxBeat + 4) * 100}px * var(--zoom))`;
            gridContent.style.position = 'relative';
            
            // Double click to select all notes
            gridContent.ondblclick = (e) => {
                if (e.target === gridContent) {
                    region.notes.forEach(n => selectedNoteIds.add(n.id));
                    openPianoRoll(track);
                }
            };

            // Lasso tool for multi-select
            gridContent.onmousedown = (e) => {
                if (e.target !== gridContent) return;
                
                selectedNoteIds.clear(); // Clear previous selection
                document.querySelectorAll('.piano-note').forEach(el => {
                    el.style.boxShadow = '';
                    el.style.border = '1px solid #f9a8d4';
                });

                const rect = gridContent.getBoundingClientRect();
                const startX = e.clientX - rect.left + grid.scrollLeft;
                const startY = e.clientY - rect.top + grid.scrollTop;

                const lasso = document.createElement('div');
                lasso.className = 'lasso-box';
                lasso.style.left = `${startX}px`;
                lasso.style.top = `${startY}px`;
                lasso.style.width = '0px';
                lasso.style.height = '0px';
                gridContent.appendChild(lasso);

                let currentX = startX;
                let currentY = startY;

                const onMouseMove = (moveEvent) => {
                    currentX = moveEvent.clientX - rect.left + grid.scrollLeft;
                    currentY = moveEvent.clientY - rect.top + grid.scrollTop;

                    lasso.style.left = `${Math.min(startX, currentX)}px`;
                    lasso.style.top = `${Math.min(startY, currentY)}px`;
                    lasso.style.width = `${Math.abs(currentX - startX)}px`;
                    lasso.style.height = `${Math.abs(currentY - startY)}px`;
                };

                const onMouseUp = () => {
                    document.removeEventListener('mousemove', onMouseMove);
                    document.removeEventListener('mouseup', onMouseUp);
                    
                    const lassoLeft = Math.min(startX, currentX);
                    const lassoRight = Math.max(startX, currentX);
                    const lassoTop = Math.min(startY, currentY);
                    const lassoBottom = Math.max(startY, currentY);

                    // Check intersections if it was an actual drag, not just a click
                    if (Math.abs(currentX - startX) > 5 || Math.abs(currentY - startY) > 5) {
                        region.notes.forEach(n => {
                            const noteTop = (108 - n.note) * 20 * zoomY;
                            const noteBottom = noteTop + 18 * zoomY;
                            const noteLeft = n.startBeat * 100 * zoom;
                            const noteRight = noteLeft + n.duration * (tempo/60) * 100 * zoom;

                            if (noteLeft < lassoRight && noteRight > lassoLeft && noteTop < lassoBottom && noteBottom > lassoTop) {
                                selectedNoteIds.add(n.id);
                            }
                        });
                    }
                    
                    lasso.remove();
                    openPianoRoll(track); // Re-render to show selections
                };

                document.addEventListener('mousemove', onMouseMove);
                document.addEventListener('mouseup', onMouseUp);
            };

            // Render Notes Interactively
            region.notes.forEach(noteObj => {
                if (!noteObj.id) noteObj.id = Date.now() + Math.random();
                
                const noteEl = document.createElement('div');
                noteEl.className = 'piano-note absolute bg-pink-500 border border-pink-300 rounded shadow-md cursor-move hover:brightness-125 z-10 transition-colors flex items-center overflow-hidden whitespace-nowrap text-white font-bold px-1';
                noteEl.style.fontSize = `${Math.max(8, 10 * zoomY)}px`;
                
                // Add Note Letters inside the block
                const noteName = notesMap[noteObj.note % 12];
                const octave = Math.floor(noteObj.note / 12) - 1;
                noteEl.innerText = track.category === 'Percussion' ? `D${noteObj.note}` : `${noteName}${octave}`;
                
                noteEl.style.height = `${18 * zoomY}px`;
                noteEl.style.top = `${(108 - noteObj.note) * 20 * zoomY + 1}px`;
                noteEl.style.left = `calc(${noteObj.startBeat * 100}px * var(--zoom))`;
                
                const durationBeats = noteObj.duration * (tempo / 60);
                noteEl.style.width = `calc(${durationBeats * 100}px * var(--zoom))`;
                
                if (selectedNoteIds.has(noteObj.id)) {
                    noteEl.style.boxShadow = '0 0 0 2px #fff';
                    noteEl.style.border = '1px solid #fff';
                }

                // Interactive Note Dragging (Pitch & Time)
                noteEl.onmousedown = (e) => {
                    e.stopPropagation();
                    
                    // Note Auditioning
                    if (Tone.context.state === 'running') {
                        if (track.category === 'Percussion') {
                            if (drumSampler && drumSampler.loaded) drumSampler.triggerAttackRelease(Tone.Frequency(noteObj.note, "midi").toNote(), "8n");
                        } else if (pianoSynth) {
                            const freq = Tone.Frequency(noteObj.note, "midi").toFrequency();
                            pianoSynth.triggerAttackRelease(freq, "8n");
                        }
                    }
                    
                    // Manage selection on click
                    if (!selectedNoteIds.has(noteObj.id)) {
                        selectedNoteIds.clear();
                        selectedNoteIds.add(noteObj.id);
                        document.querySelectorAll('.piano-note').forEach(el => {
                            el.style.boxShadow = '';
                            el.style.border = '1px solid #f9a8d4';
                        });
                        noteEl.style.boxShadow = '0 0 0 2px #fff';
                        noteEl.style.border = '1px solid #fff';
                    }

                    const startX = e.clientX;
                    const startY = e.clientY;
                    const startLeftPx = noteObj.startBeat * 100 * zoom; 
                    const startTopPx = (108 - noteObj.note) * 20 * zoomY;

                    const onMouseMove = (moveEvent) => {
                        const diffX = moveEvent.clientX - startX;
                        const diffY = moveEvent.clientY - startY;

                        // Calculate Pitch Y-axis Snapping (20px per block)
                        let newTopPx = startTopPx + diffY;
                        let newNote = 108 - Math.round(newTopPx / (20 * zoomY));
                        newNote = Math.max(21, Math.min(108, newNote)); // Stay within piano bounds

                        // Calculate Time X-axis Snapping
                        // 1 beat = 100px * zoom. Snap dynamically if heavily zoomed in!
                        const snapBeatFraction = zoom > 1.5 ? 0.25 : 0.5; // 16th note (0.25) vs 8th note (0.5)
                        const snapPx = snapBeatFraction * 100 * zoom;
                        
                        let newLeftPx = startLeftPx + diffX;
                        newLeftPx = Math.max(0, Math.round(newLeftPx / snapPx) * snapPx);
                        const newStartBeat = newLeftPx / (100 * zoom);

                        // Update Visuals Instantly
                        noteEl.style.top = `${(108 - newNote) * 20 * zoomY + 1}px`;
                        noteEl.style.left = `calc(${newStartBeat * 100}px * var(--zoom))`;

                        // Update Note Label Instantly
                        const newNoteName = notesMap[newNote % 12];
                        const newOctave = Math.floor(newNote / 12) - 1;
                        noteEl.textContent = track.category === 'Percussion' ? `D${newNote}` : `${newNoteName}${newOctave}`;

                        // Store Temporary Values
                        noteEl.dataset.newNote = newNote;
                        noteEl.dataset.newStartBeat = newStartBeat;
                    };

                    const onMouseUp = () => {
                        document.removeEventListener('mousemove', onMouseMove);
                        document.removeEventListener('mouseup', onMouseUp);
                        
                        // Commit Data if modified
                        if (noteEl.dataset.newNote || noteEl.dataset.newStartBeat) {
                            saveState();
                            if (noteEl.dataset.newNote) noteObj.note = parseInt(noteEl.dataset.newNote);
                            if (noteEl.dataset.newStartBeat) noteObj.startBeat = parseFloat(noteEl.dataset.newStartBeat);
                            
                            delete noteEl.dataset.newNote;
                            delete noteEl.dataset.newStartBeat;
                            renderTracks(); // Update the mini-preview on the timeline lane
                            openPianoRoll(track); // FORCE RE-RENDER to strictly lock in the updated letter and position
                        }
                    };
                    
                    document.addEventListener('mousemove', onMouseMove);
                    document.addEventListener('mouseup', onMouseUp);
                };

                gridContent.appendChild(noteEl);
            });

            grid.appendChild(gridContent);

            // Synchronize the piano keys scrolling with the main grid scrolling
            grid.onscroll = () => {
                keysContainer.scrollTop = grid.scrollTop;
            };

            // Restore scroll or center view automatically around the recorded notes
            if (isReRender) {
                grid.scrollTop = savedScrollTop;
                grid.scrollLeft = savedScrollLeft;
            } else if (region.notes.length > 0) {
                const firstNote = region.notes[0];
                const targetY = (108 - firstNote.note) * 20 * zoomY;
                grid.scrollTop = Math.max(0, targetY - grid.clientHeight / 2);
            } else {
                grid.scrollTop = ((108 - 60) * 20 * zoomY) - grid.clientHeight / 2; // Default to Middle C
            }
        }

        function closePianoRoll() {
            document.getElementById('pianoRoll').classList.add('hidden');
            selectedNoteIds.clear();
        }

        // Spacebar and Delete mapping
        document.addEventListener('keydown', (e) => {
            if (e.code === 'Space' && e.target.tagName !== 'INPUT') {
                e.preventDefault();
                togglePlay();
            }
            if ((e.code === 'Delete' || e.code === 'Backspace') && e.target.tagName !== 'INPUT') {
                e.preventDefault();
                
                const roll = document.getElementById('pianoRoll');
                const isRollOpen = !roll.classList.contains('hidden');

                if (isRollOpen) {
                    if (selectedNoteIds.size > 0) {
                        const track = tracks.find(t => t.id === selectedRegion.trackId);
                        if (track) {
                            const region = track.regions.find(r => r.id === selectedRegion.regionId);
                            if (region) {
                                saveState();
                                region.notes = region.notes.filter(n => !selectedNoteIds.has(n.id));
                                selectedNoteIds.clear();
                                renderTracks(); 
                                openPianoRoll(track); // Re-render silently to show removal
                            }
                        }
                    }
                } else if (selectedRegion.regionId) {
                    saveState();
                    const track = tracks.find(t => t.id === selectedRegion.trackId);
                    if (track) {
                        track.regions = track.regions.filter(r => r.id !== selectedRegion.regionId);
                        selectedRegion = { trackId: null, regionId: null };
                        renderTracks();
                        closePianoRoll();
                    }
                }
            }

            // Copy (Ctrl+C or Cmd+C)
            if ((e.ctrlKey || e.metaKey) && e.code === 'KeyC' && e.target.tagName !== 'INPUT') {
                if (selectedRegion.trackId && selectedRegion.regionId) {
                    const track = tracks.find(t => t.id === selectedRegion.trackId);
                    if (track) {
                        const region = track.regions.find(r => r.id === selectedRegion.regionId);
                        if (region) {
                            clipboardRegion = JSON.parse(JSON.stringify(region));
                            clipboardRegion.originalTrackId = track.id;
                            showMessage("Region Copied!");
                            setTimeout(() => closeModal(), 1000);
                        }
                    }
                }
            }

            // Paste (Ctrl+V or Cmd+V)
            if ((e.ctrlKey || e.metaKey) && e.code === 'KeyV' && e.target.tagName !== 'INPUT') {
                if (clipboardRegion) {
                    // Paste to the currently selected track, or default to the original track
                    let targetTrackId = selectedRegion.trackId || clipboardRegion.originalTrackId;
                    const track = tracks.find(t => t.id === targetTrackId);
                    
                    if (track) {
                        saveState();
                        const newRegion = JSON.parse(JSON.stringify(clipboardRegion));
                        newRegion.id = Date.now() + Math.random(); // Assign new unique ID
                        
                        // Assign new unique IDs to copied notes
                        if (newRegion.notes) {
                            newRegion.notes.forEach(n => n.id = Date.now() + Math.random());
                        }
                        
                        // Snap the pasted region to the current playhead position based on ruler mode
                        const snapPx = rulerMode === 'time' ? ((tempo / 60) * 25) / 4 : (getBeatWidth() / 2);
                        newRegion.left = Math.round(playheadPos / snapPx) * snapPx;
                        
                        if (!track.regions) track.regions = [];
                        track.regions.push(newRegion);
                        
                        // Auto-select the newly pasted region
                        selectedRegion = { trackId: track.id, regionId: newRegion.id };
                        renderTracks();
                        closePianoRoll(); // Close editor to focus on the timeline placement
                    }
                }
            }
        });

        // Save / Load (Local Storage)
        function saveProject() {
            const currentName = document.getElementById('projectName').value || 'Untitled Project';
            document.getElementById('saveFileName').value = currentName;
            document.getElementById('saveModal').style.display = 'flex';
        }

        function closeSaveModal() {
            document.getElementById('saveModal').style.display = 'none';
        }

        function downloadProjectFile() {
            const name = document.getElementById('saveFileName').value || 'Untitled_Project';
            document.getElementById('projectName').value = name;
            
            // Collect full state
            const projectData = { name, tracks, tempo: tempo, zoom: zoom, zoomY: zoomY, lastSaved: Date.now() };
            
            // Generate a downloadable JSON Blob
            const dataStr = "data:text/json;charset=utf-8," + encodeURIComponent(JSON.stringify(projectData));
            const downloadAnchorNode = document.createElement('a');
            downloadAnchorNode.setAttribute("href", dataStr);
            downloadAnchorNode.setAttribute("download", name + ".bontrack");
            document.body.appendChild(downloadAnchorNode); // Required for Firefox
            downloadAnchorNode.click();
            downloadAnchorNode.remove();
            
            closeSaveModal();
            showMessage(`Project saved to your computer as "${name}.bontrack"!`);
            
            // Optional: Keep a backup in local storage
            let savedProjects = JSON.parse(localStorage.getItem('bontrack_projects') || '{}');
            savedProjects[name] = projectData;
            localStorage.setItem('bontrack_projects', JSON.stringify(savedProjects));
        }

        function saveToCloud(service) {
            closeSaveModal();
            showMessage(`Connecting to ${service} requires a Google Workspace API Client ID. This integration is available in the Education/Pro version!`);
        }

        function loadProject() {
            const savedProjects = JSON.parse(localStorage.getItem('bontrack_projects') || '{}');
            const listContainer = document.getElementById('projectList');
            listContainer.innerHTML = '';
            
            if (Object.keys(savedProjects).length === 0) {
                listContainer.innerHTML = '<p class="text-gray-400 text-sm text-center mt-4">No saved projects found.</p>';
            } else {
                // Sort by most recently saved
                Object.values(savedProjects).sort((a,b) => b.lastSaved - a.lastSaved).forEach(proj => {
                    const btn = document.createElement('div');
                    btn.className = "w-full text-left p-3 bg-gray-800 hover:bg-gray-700 border border-gray-600 rounded mb-2 flex flex-col transition cursor-pointer group";
                    const date = new Date(proj.lastSaved).toLocaleString();
                    
                    btn.innerHTML = `
                        <div class="flex justify-between items-center w-full">
                            <span class="font-bold text-blue-400 group-hover:text-blue-300 transition">${proj.name}</span>
                            <button class="text-gray-500 hover:text-red-500 p-1 transition" title="Delete Project" onclick="deleteSavedProject(event, '${proj.name}')">
                                <i class="fas fa-trash"></i>
                            </button>
                        </div>
                        <span class="text-[10px] text-gray-400">${date} • ${proj.tracks ? proj.tracks.length : 0} tracks</span>
                    `;
                    
                    btn.onclick = (e) => { 
                        if(!e.target.closest('button')) {
                            loadProjectData(proj); 
                            closeLoadModal(); 
                        }
                    };
                    listContainer.appendChild(btn);
                });
            }
            document.getElementById('loadModal').style.display = 'flex';
        }
        
        function processFileLoad(event) {
            const file = event.target.files[0];
            if (!file) return;
            
            const reader = new FileReader();
            reader.onload = function(e) {
                try {
                    const project = JSON.parse(e.target.result);
                    loadProjectData(project);
                    closeLoadModal();
                } catch (err) {
                    alert("Invalid or corrupted project file.");
                }
            };
            reader.readAsText(file);
            event.target.value = ''; // Reset input so the same file can be loaded again if needed
        }

        function closeLoadModal() {
            document.getElementById('loadModal').style.display = 'none';
        }

        function deleteSavedProject(e, name) {
            e.stopPropagation();
            if(confirm(`Are you sure you want to permanently delete "${name}"?`)) {
                let savedProjects = JSON.parse(localStorage.getItem('bontrack_projects') || '{}');
                delete savedProjects[name];
                localStorage.setItem('bontrack_projects', JSON.stringify(savedProjects));
                loadProject(); // Refresh the list immediately
            }
        }

        function loadProjectData(project) {
            document.getElementById('projectName').value = project.name;
            tracks = project.tracks || [];
            
            // Restore Tempo
            if (project.tempo) {
                tempo = project.tempo;
                document.getElementById('tempoDisplay').value = tempo;
                if (Tone.Transport) Tone.Transport.bpm.value = tempo;
            }
            
            // Restore View Settings
            if (project.zoom) {
                zoom = project.zoom;
                updateZoomCSS();
            }
            if (project.zoomY) {
                zoomY = project.zoomY;
                document.documentElement.style.setProperty('--zoom-y', zoomY);
            }
            
            // Reset active selections to avoid crashing
            selectedRegion = { trackId: null, regionId: null };
            selectedNoteIds.clear();
            closePianoRoll();
            
            renderTracks();
            showMessage(`Project "${project.name}" Loaded successfully!`);
        }

        // UI Helpers
        function showMessage(msg) {
            document.getElementById('msgText').innerText = msg;
            document.getElementById('msgModal').style.display = 'flex';
        }

        function closeModal() {
            document.getElementById('msgModal').style.display = 'none';
        }
        
        // Import / Export Functions
        function openImportModal() { document.getElementById('importModal').style.display = 'flex'; }
        function closeImportModal() { document.getElementById('importModal').style.display = 'none'; }
        
        function processImport() {
            const fileInput = document.getElementById('importFile');
            if(fileInput.files.length > 0) {
                const fileName = fileInput.files[0].name;
                closeImportModal();
                showMessage(`Imported ${fileName} successfully! (Mockup)`);
            } else {
                alert("Please select a file first.");
            }
        }

        function openExportModal() { document.getElementById('exportModal').style.display = 'flex'; }
        function closeExportModal() { document.getElementById('exportModal').style.display = 'none'; }

        function processExport(destination) {
            const format = document.getElementById('exportFormat').value;
            
            if (destination !== 'Local') {
                closeExportModal();
                showMessage(`Exporting ${format} files to ${destination} requires a Google Workspace API Client ID. This integration is available in the Education/Pro version!`);
                return;
            }

            if (format === 'WAV') {
                exportWav();
            } else {
                exportMock(format);
            }
        }

        function exportMock(format) {
            closeExportModal();
            showMessage(`Exporting to ${format} format requires a backend server or heavy encoding libraries. This feature is available in the Pro version!`);
        }

        // Drum Machine Logic
        const drumInstruments = [
            { name: 'Crash', note: 49, color: 'text-yellow-400' },
            { name: 'Hi-Hat', note: 42, color: 'text-blue-400' },
            { name: 'Snare', note: 38, color: 'text-green-400' },
            { name: 'Kick', note: 36, color: 'text-red-400' }
        ];
        let drumGridState = {};

        async function openDrumMachine() {
            await initAudio(); // Ensure audio context is ready for auditioning
            if (Object.keys(drumGridState).length === 0) {
                // Initialize clean grid on first open
                drumGridState = { 49: [], 42: [], 38: [], 36: [] }; 
                for(let i=0; i<16; i++) {
                    drumGridState[49].push(false);
                    drumGridState[42].push(false);
                    drumGridState[38].push(false);
                    drumGridState[36].push(false);
                }
            }
            renderDrumGrid();
            document.getElementById('drumMachineModal').style.display = 'flex';
        }

        function renderDrumGrid() {
            const container = document.getElementById('drumGridContainer');
            container.innerHTML = '';
            
            // Generate Header Row for Beat Numbers
            const headerRow = document.createElement('div');
            headerRow.className = 'flex items-center gap-2 mb-2';
            const emptyLabel = document.createElement('div');
            emptyLabel.className = 'w-14 pr-2'; // Placeholder to align with instrument labels
            headerRow.appendChild(emptyLabel);

            for (let beat = 0; beat < 4; beat++) {
                const beatHeaderGroup = document.createElement('div');
                beatHeaderGroup.className = 'flex gap-2 p-1 border border-transparent';
                
                for (let sub = 0; sub < 4; sub++) {
                    const label = document.createElement('div');
                    label.className = 'w-8 text-center text-[11px] font-extrabold text-gray-400';
                    if (sub === 0) label.innerText = beat + 1;
                    else if (sub === 2) label.innerText = '&';
                    else label.innerText = '';
                    beatHeaderGroup.appendChild(label);
                }
                headerRow.appendChild(beatHeaderGroup);
            }
            container.appendChild(headerRow);
            
            // Generate Instrument Rows
            drumInstruments.forEach(inst => {
                const row = document.createElement('div');
                row.className = 'flex items-center gap-2 mt-1';
                
                const label = document.createElement('div');
                label.className = `w-14 text-[10px] uppercase font-bold text-right pr-2 ${inst.color}`;
                label.innerText = inst.name;
                row.appendChild(label);
                
                // Loop through 4 beats, rendering a wrapped group of 4 subdivisions (16ths) for each
                for (let beat = 0; beat < 4; beat++) {
                    const beatGroup = document.createElement('div');
                    beatGroup.className = 'flex gap-2 p-1 rounded border border-gray-600 bg-gray-800/50 shadow-inner';

                    for (let sub = 0; sub < 4; sub++) {
                        const step = beat * 4 + sub;
                        const btn = document.createElement('div');
                        const isActive = drumGridState[inst.note][step];
                        const isDownbeat = sub === 0; // The first note of the group of 4
                        
                        btn.className = `w-8 h-8 rounded border cursor-pointer flex items-center justify-center transition-colors ${isActive ? 'bg-pink-500 border-pink-300 shadow-[0_0_8px_rgba(236,72,153,0.6)]' : (isDownbeat ? 'bg-gray-600 border-gray-500' : 'bg-gray-800 border-gray-700')} hover:border-white`;
                        
                        btn.onclick = () => {
                            drumGridState[inst.note][step] = !drumGridState[inst.note][step];
                            // Audition note if activated
                            if (drumGridState[inst.note][step] && Tone.context.state === 'running') {
                                 if(inst.note === 36) kickSynth.triggerAttackRelease("C1", "8n");
                                 else if(inst.note === 38) snareSynth.triggerAttackRelease("8n");
                                 else if(inst.note === 42) hihatSynth.triggerAttackRelease("8n");
                                 else if(inst.note === 49) crashSynth.triggerAttackRelease("8n");
                            }
                            renderDrumGrid();
                        };
                        beatGroup.appendChild(btn);
                    }
                    row.appendChild(beatGroup);
                }
                container.appendChild(row);
            });
        }

        function clearDrumGrid() {
            Object.keys(drumGridState).forEach(note => {
                for(let i=0; i<16; i++) drumGridState[note][i] = false;
            });
            renderDrumGrid();
        }

        function closeDrumMachine() {
            document.getElementById('drumMachineModal').style.display = 'none';
        }

        function insertDrumBeat() {
            let notesToInsert = [];
            
            Object.keys(drumGridState).forEach(noteStr => {
                const note = parseInt(noteStr);
                drumGridState[note].forEach((isActive, step) => {
                    if (isActive) {
                        notesToInsert.push({
                            id: Date.now() + Math.random(),
                            note: note,
                            velocity: 100, // Standard velocity
                            startBeat: step * 0.25, // 16th note steps (0.25 beats per step)
                            duration: 0.25
                        });
                    }
                });
            });

            if (notesToInsert.length === 0) {
                alert("Please draw at least one note before inserting!");
                return;
            }

            // Find an armed percussion track, or any percussion track, or create a new one
            let track = tracks.find(t => t.category === 'Percussion' && t.armed);
            if (!track) track = tracks.find(t => t.category === 'Percussion');
            if (!track) {
                addTrack('Drum Machine');
                track = tracks[tracks.length - 1];
                track.category = 'Percussion';
                track.instrument = 'Synth Drums';
            }

            saveState();
            
            // Snap the inserted region to the playhead based on current visual ruler mode
            const snapPx = rulerMode === 'time' ? ((tempo / 60) * 25) / 10 : 6.25;
            const leftPx = Math.round(playheadPos / snapPx) * snapPx;

            if (!track.regions) track.regions = [];
            const newRegion = {
                id: Date.now() + Math.random(),
                name: 'Drawn Beat',
                color: track.color,
                left: leftPx,
                width: 100, // 1 bar = 4 beats = 100px width
                originalWidth: 100,
                notes: notesToInsert
            };
            
            track.regions.push(newRegion);
            
            // Auto-select the newly inserted region
            selectedRegion = { trackId: track.id, regionId: newRegion.id };
            
            renderTracks();
            closeDrumMachine();
            
            // Pop up a quick confirmation message
            document.getElementById('msgTitle').innerText = "Success";
            showMessage("Drum beat inserted at playhead position!");
            setTimeout(() => closeModal(), 1500); 
        }

        async function exportWav() {
            closeExportModal();
            showMessage("Rendering WAV file... Please wait.");
            
            await initAudio();
            
            // Create a Tone Recorder
            const recorder = new Tone.Recorder();
            Tone.Destination.connect(recorder);
            
            // Start recording and transport
            recorder.start();
            Tone.Transport.stop();
            Tone.Transport.seconds = 0;
            scheduleRegions();
            Tone.Transport.start();
            
            // Calculate project duration based on the furthest region
            let maxDurationSeconds = 2; // default minimum
            tracks.forEach(t => {
                if(t.regions) {
                    t.regions.forEach(r => {
                        const endBeat = (r.left / 100) * 4 + (r.width / 100) * 4;
                        const endSeconds = endBeat * (60 / tempo);
                        if(endSeconds > maxDurationSeconds) maxDurationSeconds = endSeconds;
                    });
                }
            });

            // Wait for the track to play through (plus 1 second for reverb/tail)
            setTimeout(async () => {
                Tone.Transport.stop();
                const recording = await recorder.stop();
                Tone.Destination.disconnect(recorder);
                
                // Create download link
                const url = URL.createObjectURL(recording);
                const anchor = document.createElement("a");
                anchor.download = document.getElementById('projectName').value + ".wav";
                anchor.href = url;
                anchor.click();
                
                closeModal(); // Hide rendering message
            }, (maxDurationSeconds + 1) * 1000);
        }

    </script>
</body>
</html>
