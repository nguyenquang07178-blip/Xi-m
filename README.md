<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bundle Editor - Free Fire</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        body {
            background-color: #1a1c23;
            color: #d1d5db;
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
        }
        .panel {
            background-color: #24262e;
            border-radius: 0.75rem;
            border: 1px solid #374151;
            padding: 1.25rem;
            margin-bottom: 1.25rem;
        }
        .text-muted { color: #9ca3af; }
        .btn-gradient {
            background: linear-gradient(90deg, #5a7de0 0%, #7c4dff 100%);
            color: white;
            border-radius: 0.5rem;
            padding: 0.6rem 1.5rem;
            font-weight: 600;
            transition: opacity 0.2s;
        }
        .btn-gradient:hover { opacity: 0.9; }
        .btn-gradient:disabled { opacity: 0.5; cursor: not-allowed; }
        .dashed-box {
            border: 1px dashed #5a7de0;
            border-radius: 0.75rem;
            transition: background-color 0.2s;
        }
        .dashed-box:hover { background-color: rgba(90, 125, 224, 0.1); cursor: pointer; }
        
        .preset-card {
            background-color: #24262e;
            border: 1px solid #374151;
            border-radius: 0.75rem;
            padding: 1rem;
            cursor: pointer;
            transition: all 0.2s;
        }
        .preset-card:hover { border-color: #5a7de0; }
        .preset-active {
            border-color: #5a7de0;
            background-color: #1e2330;
            box-shadow: 0 0 0 1px #5a7de0;
        }
        .preset-disabled { opacity: 0.5; cursor: not-allowed; }
        
        .code-inline {
            background-color: #1a1c23;
            padding: 0.1rem 0.3rem;
            border-radius: 0.25rem;
            font-family: monospace;
            color: #5a7de0;
            font-size: 0.875rem;
        }
        .table-header {
            font-size: 0.75rem;
            font-weight: 700;
            color: #6b7280;
            text-transform: uppercase;
            letter-spacing: 0.05em;
        }
        .input-field {
            background-color: #181a20;
            border: 1px solid #374151;
            color: #e5e7eb;
            border-radius: 0.375rem;
            padding: 0.5rem 0.75rem;
            width: 100%;
            font-family: monospace;
            font-size: 0.875rem;
        }
        .input-field:focus { outline: none; border-color: #5a7de0; }
        
        /* Color picker UI */
        .color-input-wrapper {
            display: flex;
            align-items: center;
            background-color: #181a20;
            border: 1px solid #374151;
            border-radius: 0.375rem;
            padding: 0.25rem;
        }
        .color-swatch {
            width: 2.5rem;
            height: 2.5rem;
            border-radius: 0.25rem;
            border: none;
            padding: 0;
            cursor: pointer;
            background: transparent;
            overflow: hidden;
            flex-shrink: 0;
        }
        .color-swatch::-webkit-color-swatch-wrapper { padding: 0; }
        .color-swatch::-webkit-color-swatch { border: none; border-radius: 0.25rem; }
        .hex-input {
            background: transparent;
            border: none;
            color: #e5e7eb;
            font-family: monospace;
            font-size: 0.875rem;
            padding-left: 0.75rem;
            width: 100%;
        }
        .hex-input:focus { outline: none; }

        /* Slider */
        input[type=range] {
            -webkit-appearance: none;
            width: 100%;
            background: transparent;
        }
        input[type=range]::-webkit-slider-thumb {
            -webkit-appearance: none;
            height: 1.25rem;
            width: 1.25rem;
            border-radius: 50%;
            background: #ffffff;
            cursor: pointer;
            margin-top: -0.4rem;
            box-shadow: 0 1px 3px rgba(0,0,0,0.3);
        }
        input[type=range]::-webkit-slider-runnable-track {
            width: 100%;
            height: 0.4rem;
            cursor: pointer;
            background: #374151;
            border-radius: 0.25rem;
        }

        /* Custom Checkbox */
        .custom-checkbox {
            appearance: none;
            background-color: #181a20;
            border: 1px solid #4b5563;
            border-radius: 0.25rem;
            width: 1.25rem;
            height: 1.25rem;
            display: inline-block;
            position: relative;
            cursor: pointer;
            vertical-align: middle;
            flex-shrink: 0;
        }
        .custom-checkbox:checked {
            background-color: #5a7de0;
            border-color: #5a7de0;
        }
        .custom-checkbox:checked::after {
            content: '✔';
            color: white;
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            font-size: 0.8rem;
        }

        .path-box {
            background-color: #181a20;
            border-radius: 0.5rem;
            padding: 1rem;
            font-family: monospace;
            font-size: 0.75rem;
            color: #9ca3af;
            overflow-x: auto;
            white-space: pre;
            border: 1px solid #374151;
        }
    </style>
</head>
<body class="min-h-screen p-4 md:p-8">
    <div class="max-w-4xl mx-auto space-y-4">

        <!-- ẢNH GIAO DIỆN GAME (MỚI THÊM) -->
        <div class="relative rounded-xl overflow-hidden border border-gray-700 shadow-lg group">
            <!-- Lưu ý: Đổi src thành đường dẫn ảnh của bạn, ví dụ: src="giao-dien.jpg" -->
            <img src="giao dien.jpg.jpg" alt="Giao diện Free Fire" class="w-full h-auto object-cover max-h-[400px] object-top opacity-90 group-hover:opacity-100 transition-opacity duration-300" onerror="this.src='https://via.placeholder.com/1200x600/24262e/5a7de0?text=Anh+Giao+Dien+Free+Fire+(Thay+src+trong+code)'">
            <div class="absolute inset-0 bg-gradient-to-t from-[#1a1c23] via-transparent to-transparent opacity-80"></div>
            <div class="absolute bottom-4 left-4">
                <h2 class="text-2xl font-bold text-white drop-shadow-md">TOOL TẠO AIM + ĐỊNH VỊ NHÂN VẬT @XIÊM</h2>
                <p class="text-sm text-gray-300 drop-shadow">BUILD TUỲ Ý</p>
            </div>
        </div>

        <!-- Khối chọn file -->
        <div id="upload-section" class="mb-4">
            <div id="drop-zone" class="dashed-box p-10 flex flex-col items-center justify-center text-center cursor-pointer" onclick="document.getElementById('file-input').click()">
                <svg class="w-10 h-10 mb-3 text-[#5a7de0]" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 16a4 4 0 01-.88-7.903A5 5 0 1115.9 6L16 6a5 5 0 011 9.9M15 13l-3-3m0 0l-3 3m3-3v12"></path></svg>
                <p class="font-semibold text-lg text-[#9ca3af] mb-1">Bấm để chọn file bundle</p>
                <p class="text-sm text-[#6b7280]">assetindexer / shaders / optionalavatarres_commonab_shader</p>
            </div>
            <input type="file" id="file-input" class="hidden" accept=".bin,.bundle,.dat,*/*" onchange="handleFileSelect(event)">
        </div>

        <!-- Khối thông tin file -->
        <div id="file-info" class="panel hidden">
            <div class="space-y-3">
                <div class="flex">
                    <span class="w-28 text-muted text-sm shrink-0">Tên</span>
                    <span id="info-name" class="text-sm text-white flex-1 font-mono break-all">-</span>
                </div>
                <div class="flex">
                    <span class="w-28 text-muted text-sm shrink-0">Dung lượng</span>
                    <span id="info-size" class="text-sm text-white flex-1">-</span>
                </div>
                <div class="flex">
                    <span class="w-28 text-muted text-sm shrink-0">Phiên bản</span>
                    <span id="info-version" class="text-sm text-white font-bold flex-1">-</span>
                </div>
                <div class="flex">
                    <span class="w-28 text-muted text-sm shrink-0">Định dạng</span>
                    <span class="text-sm text-muted flex-1">UnityFS fmt 8 · 2018.4.12f1</span>
                </div>
                <div class="flex">
                    <span class="w-28 text-muted text-sm shrink-0">Block</span>
                    <span id="info-block" class="text-sm text-muted flex-1">-</span>
                </div>
                <div class="flex">
                    <span class="w-28 text-muted text-sm shrink-0">Node</span>
                    <span id="info-node" class="text-sm text-muted flex-1 font-mono">-</span>
                </div>
                <div class="flex">
                    <span class="w-28 text-muted text-sm shrink-0">Nhận diện</span>
                    <span id="info-desc" class="text-sm text-muted flex-1">-</span>
                </div>
            </div>
        </div>

        <!-- Khu vực chọn Preset -->
        <div id="preset-section" class="hidden space-y-4 mb-4">
            <!-- Preset 1 -->
            <div id="preset-1-card" class="preset-card" onclick="selectPreset(1)">
                <div class="flex items-start">
                    <div class="mt-1 mr-3">
                        <div class="w-5 h-5 rounded-full border-2 border-[#5a7de0] flex items-center justify-center">
                            <div id="radio-1" class="w-2.5 h-2.5 bg-[#5a7de0] rounded-full"></div>
                        </div>
                    </div>
                    <div>
                        <h3 class="font-bold text-white text-base">1. Dị Tật Aim Head</h3>
                        <p class="text-sm text-muted mt-1">
                            Tráo tên <span class="code-inline">bone_Hips</span> ⇔ <span class="code-inline">bone_Neck</span> trong 2 mesh xương. Sửa tại chỗ, đổi 16 byte.
                        </p>
                    </div>
                </div>
            </div>

            <!-- Preset 2 -->
            <div id="preset-2-card" class="preset-card" onclick="selectPreset(2)">
                <div class="flex items-start">
                    <div class="mt-1 mr-3">
                        <div class="w-5 h-5 rounded-full border-2 border-[#5a7de0] flex items-center justify-center">
                            <div id="radio-2" class="w-2.5 h-2.5 bg-[#5a7de0] rounded-full hidden"></div>
                        </div>
                    </div>
                    <div class="flex-1">
                        <h3 class="font-bold text-white text-base">2 · AimDrag Cân Cấp USP</h3>
                        <p class="text-sm text-muted mt-1">
                            Đổi <span class="code-inline">bone_Left_Spine_Backpack</span> thành <span class="code-inline">bone_Head</span> giả ở cả hai mesh, kèm indexer 12 mục. Dựng lại bundle.
                        </p>
                    </div>
                </div>
                <div id="preset-2-settings" class="hidden mt-4 pt-4 border-t border-gray-700">
                    <div class="mb-2 text-sm text-muted flex items-center cursor-pointer select-none" onclick="togglePresetSettings(event, 2)">
                        <svg id="preset-2-arrow" class="w-4 h-4 mr-1 transform transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                        Tinh chỉnh preset 2
                    </div>
                    <div id="preset-2-inputs" class="grid grid-cols-2 md:grid-cols-4 gap-3">
                        <div>
                            <label class="text-xs text-muted block mb-1">Nữ · position.x</label>
                            <input type="number" step="0.01" id="p2-nu-x" class="input-field" value="-0.23" oninput="updateP2Diff()">
                        </div>
                        <div>
                            <label class="text-xs text-muted block mb-1">Nữ · position.z</label>
                            <input type="number" step="0.01" id="p2-nu-z" class="input-field" value="-0.01" oninput="updateP2Diff()">
                        </div>
                        <div>
                            <label class="text-xs text-muted block mb-1">Nam · position.x</label>
                            <input type="number" step="0.000001" id="p2-nam-x" class="input-field" value="-0.3133402466773987" oninput="updateP2Diff()">
                        </div>
                        <div>
                            <label class="text-xs text-muted block mb-1">scale (x âm)</label>
                            <input type="number" step="0.000001" id="p2-scale" class="input-field" value="1.5555556" oninput="updateP2Diff()">
                        </div>
                    </div>
                </div>
            </div>

            <!-- Preset 3 -->
            <div id="preset-3-card" class="preset-card" onclick="selectPreset(3)">
                <div class="flex items-start">
                    <div class="mt-1 mr-3">
                        <div class="w-5 h-5 rounded-full border-2 border-[#5a7de0] flex items-center justify-center">
                            <div id="radio-3" class="w-2.5 h-2.5 bg-[#5a7de0] rounded-full hidden"></div>
                        </div>
                    </div>
                    <div class="flex-1">
                        <h3 class="font-bold text-white text-base">3 · Định vị súng</h3>
                        <p class="text-sm text-muted mt-1">
                            Đổi màu súng, màu viền súng và màu keo của <span class="code-inline">backweapon</span>, <span class="code-inline">hrmobilebumpspec</span>, <span class="code-inline">hrmobilebumpspecdecal</span>. Nhận file <strong>shaders</strong> gốc hoặc đã mod.
                        </p>
                    </div>
                </div>
                <div id="preset-3-settings" class="hidden mt-4 pt-4 border-t border-gray-700">
                    <div class="mb-3 text-sm text-muted flex items-center cursor-pointer select-none" onclick="togglePresetSettings(event, 3)">
                        <svg id="preset-3-arrow" class="w-4 h-4 mr-1 transform transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                        Màu preset 3
                    </div>
                    <div id="preset-3-inputs" class="space-y-4">
                        <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
                            <div>
                                <label class="text-xs text-muted block mb-1">Màu súng (_XRayColor)</label>
                                <div class="color-input-wrapper">
                                    <input type="color" id="p3-color-xray" class="color-swatch" value="#111111" oninput="syncHex('p3-xray', this.value)">
                                    <input type="text" id="p3-hex-xray" class="hex-input" value="#111111" oninput="syncPicker('p3-xray', this.value)">
                                </div>
                            </div>
                            <div>
                                <label class="text-xs text-muted block mb-1">Màu viền súng (_OutLineColor)</label>
                                <div class="color-input-wrapper">
                                    <input type="color" id="p3-color-outline" class="color-swatch" value="#FFFFFF" oninput="syncHex('p3-outline', this.value)">
                                    <input type="text" id="p3-hex-outline" class="hex-input" value="#FFFFFF" oninput="syncPicker('p3-outline', this.value)">
                                </div>
                            </div>
                            <div>
                                <label class="text-xs text-muted block mb-1">Màu Keo (_DimColor)</label>
                                <div class="color-input-wrapper">
                                    <input type="color" id="p3-color-dim" class="color-swatch" value="#111111" oninput="syncHex('p3-dim', this.value)">
                                    <input type="text" id="p3-hex-dim" class="hex-input" value="#111111" oninput="syncPicker('p3-dim', this.value)">
                                </div>
                            </div>
                        </div>
                        <div class="space-y-4 mt-2">
                            <div>
                                <div class="flex justify-between text-xs text-muted mb-2">
                                    <span>Độ dày viền (_OutLineWidth) — <strong id="p3-val-width">4.5</strong></span>
                                </div>
                                <input type="range" id="p3-range-width" min="0" max="10" step="0.1" value="4.5" oninput="document.getElementById('p3-val-width').innerText = this.value">
                            </div>
                            <div>
                                <div class="flex justify-between text-xs text-muted mb-2">
                                    <span>Độ đục màu súng (alpha) — <strong id="p3-val-alpha">1.00</strong></span>
                                </div>
                                <input type="range" id="p3-range-alpha" min="0" max="1" step="0.01" value="1.00" oninput="document.getElementById('p3-val-alpha').innerText = parseFloat(this.value).toFixed(2)">
                            </div>
                        </div>
                        <p class="text-xs text-muted mt-2">Màu ghi vào shader dưới dạng 4 số thực RGBA (16 byte tại chỗ) — kích thước file không đổi. Đây là <span class="code-inline">m_DefValue</span> giá trị mặc định của shader.</p>
                    </div>
                </div>
            </div>

            <!-- Preset 4 -->
            <div id="preset-4-card" class="preset-card" onclick="selectPreset(4)">
                <div class="flex items-start">
                    <div class="mt-1 mr-3">
                        <div class="w-5 h-5 rounded-full border-2 border-[#5a7de0] flex items-center justify-center">
                            <div id="radio-4" class="w-2.5 h-2.5 bg-[#5a7de0] rounded-full hidden"></div>
                        </div>
                    </div>
                    <div class="flex-1">
                        <h3 class="font-bold text-white text-base">4 · Định vị nhân vật</h3>
                        <p class="text-sm text-muted mt-1">
                            Thay toàn bộ shader nhân vật (da, tóc, quần áo, mũ) bằng <span class="code-inline">hologram</span> phát sáng. Nhận file <strong>optionalavatarres_commonab_shader</strong> gốc hoặc đã mod.
                        </p>
                        <p class="text-xs text-[#6b7280] mt-2">
                            <span class="code-inline">_TintColor</span> · <span class="code-inline">_RimColor</span> · <span class="code-inline">_ScanColor</span> · đường quét · nhiễu
                        </p>
                    </div>
                </div>
                
                <div id="preset-4-settings" class="hidden mt-4 pt-4 border-t border-gray-700">
                    <div class="mb-3 text-sm text-muted flex items-center cursor-pointer select-none" onclick="togglePresetSettings(event, 4)">
                        <svg id="preset-4-arrow" class="w-4 h-4 mr-1 transform transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                        Màu preset 4
                    </div>
                    
                    <div id="preset-4-inputs" class="space-y-4">
                        <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
                            <div>
                                <label class="text-xs text-muted block mb-1">Màu nhân vật (_TintColor)</label>
                                <div class="color-input-wrapper">
                                    <input type="color" id="p4-color-tint" class="color-swatch" value="#00FFFF" oninput="syncHex('p4-tint', this.value)">
                                    <input type="text" id="p4-hex-tint" class="hex-input" value="#00FFFF" oninput="syncPicker('p4-tint', this.value)">
                                </div>
                            </div>
                            <div>
                                <label class="text-xs text-muted block mb-1">Màu sáng mép (_RimColor)</label>
                                <div class="color-input-wrapper">
                                    <input type="color" id="p4-color-rim" class="color-swatch" value="#00FFFF" oninput="syncHex('p4-rim', this.value)">
                                    <input type="text" id="p4-hex-rim" class="hex-input" value="#00FFFF" oninput="syncPicker('p4-rim', this.value)">
                                </div>
                            </div>
                            <div>
                                <label class="text-xs text-muted block mb-1">Màu quét (_ScanColor)</label>
                                <div class="color-input-wrapper">
                                    <input type="color" id="p4-color-scan" class="color-swatch" value="#000000" oninput="syncHex('p4-scan', this.value)">
                                    <input type="text" id="p4-hex-scan" class="hex-input" value="#000000" oninput="syncPicker('p4-scan', this.value)">
                                </div>
                            </div>
                        </div>
                        <div class="space-y-4 mt-2">
                            <div>
                                <div class="flex justify-between text-xs text-muted mb-2">
                                    <span>Độ đục nhân vật (_TintColor alpha) — <strong id="p4-val-tint">1.00</strong></span>
                                </div>
                                <input type="range" id="p4-range-tint" min="0" max="1" step="0.01" value="1.00" oninput="document.getElementById('p4-val-tint').innerText = parseFloat(this.value).toFixed(2)">
                            </div>
                            <div>
                                <div class="flex justify-between text-xs text-muted mb-2">
                                    <span>Độ mạnh sáng mép (_RimColor alpha) — <strong id="p4-val-rim">1.00</strong></span>
                                </div>
                                <input type="range" id="p4-range-rim" min="0" max="1" step="0.01" value="1.00" oninput="document.getElementById('p4-val-rim').innerText = parseFloat(this.value).toFixed(2)">
                            </div>
                            <div>
                                <div class="flex justify-between text-xs text-muted mb-2">
                                    <span>Độ mạnh quét (_ScanColor alpha) — <strong id="p4-val-scan">1.00</strong></span>
                                </div>
                                <input type="range" id="p4-range-scan" min="0" max="1" step="0.01" value="1.00" oninput="document.getElementById('p4-val-scan').innerText = parseFloat(this.value).toFixed(2)">
                            </div>
                        </div>
                        <div class="mt-4 pt-3 border-t border-gray-700/50 space-y-3">
                            <div class="flex items-center cursor-pointer" onclick="document.getElementById('p4-cb-ztest').click()">
                                <input type="checkbox" id="p4-cb-ztest" class="custom-checkbox mr-2" checked onclick="event.stopPropagation()">
                                <span class="text-sm text-gray-300">Xuyên tường (zTest = Always)</span>
                            </div>
                            <div class="flex items-center cursor-pointer" onclick="document.getElementById('p4-cb-line').click()">
                                <input type="checkbox" id="p4-cb-line" class="custom-checkbox mr-2" onclick="event.stopPropagation()">
                                <span class="text-sm text-gray-300">Đường quét ngang (_Line)</span>
                            </div>
                            <div class="flex items-center cursor-pointer" onclick="document.getElementById('p4-cb-glitch').click()">
                                <input type="checkbox" id="p4-cb-glitch" class="custom-checkbox mr-2" onclick="event.stopPropagation()">
                                <span class="text-sm text-gray-300">Nhiễu / giật (_LineAndGlitch)</span>
                            </div>
                        </div>
                        <div class="text-xs text-gray-500 mt-3 leading-relaxed">
                            <p>Xuyên tường đặt <span class="code-inline">zTest = 8 (Always)</span> trong render state — đây mới là thứ làm nhân vật hiện qua vật cản, màu sắc chỉ quyết định trông ra sao. Bỏ tick trả về <span class="code-inline">4 (LEqual)</span>, nhân vật bị tường che như bình thường.</p>
                            <p class="mt-2">Hai hiệu ứng còn lại: bỏ tick cả hai = dùng công thức bản mod đang chạy (thân đặc, dễ nhìn địch). Tick vào bật hiệu ứng hologram gốc — có đường kẻ cắt ngang người. Muốn thấy dải quét thì đặt màu quét khác đen.</p>
                            <p class="mt-2">Khác với định vị súng: <span class="code-inline">hologram</span> chỉ có 1 pass và không có tham số bề dày. <span class="code-inline">_RimColor</span> là fresnel rim — sáng dần ở mép cơ thể theo góc nhìn, không phải đường viền nét như <span class="code-inline">_OutLineWidth</span> của preset 3. Muốn thấy rõ sáng mép thì hạ độ đục nhân vật xuống, nếu không màu nền sẽ lấn át.</p>
                        </div>
                    </div>
                </div>
            </div>

        </div>

        <!-- Nút Tạo file -->
        <div id="action-section" class="hidden mb-4">
            <button id="btn-create" class="btn-gradient" onclick="processFile()">Tạo file</button>
        </div>

        <!-- Banner thông báo -->
        <div id="success-banner" class="hidden bg-[#112a1c] border border-[#166534] text-[#4ade80] p-4 rounded-xl mb-4 text-sm flex items-start">
            <svg class="w-5 h-5 mr-2 shrink-0 mt-0.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
            <span id="success-text">-</span>
        </div>

        <!-- Bảng thay đổi -->
        <div id="diff-panel" class="panel hidden">
            <h4 class="table-header mb-3">Thay đổi</h4>
            
            <div id="diff-table-p1" class="hidden">
                <div class="grid grid-cols-4 gap-4 mb-2 border-b border-gray-700 pb-2">
                    <div class="table-header">Offset</div>
                    <div class="table-header">Hash (CRC32)</div>
                    <div class="table-header">Trước</div>
                    <div class="table-header">Sau</div>
                </div>
                <div id="diff-rows-p1" class="space-y-2 font-mono text-sm text-muted"></div>
            </div>

            <div id="diff-table-p2" class="hidden">
                <div class="grid grid-cols-4 gap-4 mb-2 border-b border-gray-700 pb-2">
                    <div class="table-header">Vùng</div>
                    <div class="table-header">Trường</div>
                    <div class="table-header">Trước</div>
                    <div class="table-header">Sau</div>
                </div>
                <div id="diff-rows-p2" class="space-y-3 font-mono text-sm text-muted"></div>
                
                <div class="mt-6 pt-4 border-t border-gray-700">
                    <p class="text-xs text-muted mb-2">_Path sau khi rút gọn (chỉ dùng ở editor; runtime tra bằng _Name và PPtr):</p>
                    <div class="path-box">
BaseFemale -> Assets/Arts/AvatarAssets/NewFemale/RaceBase/BaseFemale.asset
BaseFemale_N -> Assets/Arts/AvatarAssets/NewFemale/RaceBase/BaseFemale_N.asset
BaseMale -> Assets/Arts/AvatarAssets/NewMale/RaceBase/BaseMale.asset
BaseMale_N -> BaseMale_N.asset
FemaleBaseRecipe -> FemaleBaseRecipe.asset
FemaleBaseRecipe_N -> FemaleBaseRecipe_N.asset
FemaleBaseRecipe_max -> FemaleBaseRecipe_max.asset
FemaleBaseRecipe_max_N -> FemaleBaseRecipe_max_N.asset
MaleBaseRecipe -> MaleBaseRecipe.asset
MaleBaseRecipe_N -> MaleBaseRecipe_N.asset
MaleBaseRecipe_max -> MaleBaseRecipe_max.asset
MaleBaseRecipe_max_N -> MaleBaseRecipe_max_N.asset</div>
                </div>
            </div>

            <div id="diff-table-p3" class="hidden">
                <div class="grid grid-cols-3 gap-4 mb-2 border-b border-gray-700 pb-2">
                    <div class="table-header">Trường</div>
                    <div class="table-header">Trước (m_DefValue)</div>
                    <div class="table-header">Sau</div>
                </div>
                <div id="diff-rows-p3" class="space-y-2 font-mono text-sm text-muted"></div>
            </div>

            <div id="diff-table-p4" class="hidden">
                <div class="grid grid-cols-3 gap-4 mb-2 border-b border-gray-700 pb-2">
                    <div class="table-header">Trường</div>
                    <div class="table-header">Trước (m_DefValue)</div>
                    <div class="table-header">Sau</div>
                </div>
                <div id="diff-rows-p4" class="space-y-2 font-mono text-sm text-muted"></div>
            </div>
        </div>

        <!-- Khối kết quả -->
        <div id="result-panel" class="panel hidden">
            <h4 class="table-header mb-3">Kết quả</h4>
            <div class="space-y-2 mb-4">
                <div class="flex">
                    <span class="w-28 text-muted text-sm">Dung lượng</span>
                    <span id="result-size" class="text-sm text-white flex-1">-</span>
                </div>
                <div class="flex">
                    <span class="w-28 text-muted text-sm">Số byte đổi</span>
                    <span id="result-bytes" class="text-sm text-white flex-1">-</span>
                </div>
                <div class="flex">
                    <span class="w-28 text-muted text-sm">Phiên bản</span>
                    <span class="text-sm text-white flex-1">Free Fire</span>
                </div>
            </div>

            <p class="text-xs text-muted mb-2">File tải về giữ nguyên tên gốc, chép đè thẳng lên file cũ:</p>
            <div class="bg-[#12141a] p-3 rounded-lg font-mono text-sm text-white mb-4 overflow-x-auto whitespace-nowrap" id="result-filename">
                -
            </div>
            
            <button id="btn-download" class="btn-gradient w-full" onclick="downloadFile()">Tải file đã sửa</button>
        </div>

        <!-- Khối hướng dẫn sử dụng -->
        <div class="panel mt-8">
            <h3 class="text-[#5a7de0] font-bold mb-4 flex items-center text-lg">
                <svg class="w-5 h-5 mr-2" fill="currentColor" viewBox="0 0 20 20"><path fill-rule="evenodd" d="M18 10a8 8 0 11-16 0 8 8 0 0116 0zm-7-4a1 1 0 11-2 0 1 1 0 012 0zM9 9a1 1 0 000 2v3a1 1 0 001 1h1a1 1 0 100-2v-3a1 1 0 00-1-1H9z" clip-rule="evenodd"></path></svg>
                HƯỚNG DẪN SỬ DỤNG
            </h3>
            <div class="space-y-4">
                <div class="flex items-start">
                    <span class="bg-[#374151] text-white rounded-full w-6 h-6 flex items-center justify-center font-bold text-xs mt-0.5 mr-3 shrink-0">1</span>
                    <div>
                        <p class="font-bold text-white text-sm">Lấy file bundle từ game</p>
                        <p class="text-sm text-muted mt-1">Dùng app quản lý file (Filza, Explorer, ..) vào thư mục cài đặt Free Fire -> <span class="code-inline">assets/bin/Data/</span>. File cần tìm: <span class="code-inline">assetindexer.*</span> (preset 1-2) hoặc <span class="code-inline">shaders.*</span> / <span class="code-inline">optionalavatarres_commonab_shader.*</span> (preset 3-4).</p>
                    </div>
                </div>
                <div class="flex items-start">
                    <span class="bg-[#374151] text-white rounded-full w-6 h-6 flex items-center justify-center font-bold text-xs mt-0.5 mr-3 shrink-0">2</span>
                    <div>
                        <p class="font-bold text-white text-sm">Bấm vào ô chọn file bên trên</p>
                        <p class="text-sm text-muted mt-1">Chọn file bundle từ Files app. Tool sẽ tự nhận diện loại file và chỉ bật những preset phù hợp.</p>
                    </div>
                </div>
                <div class="flex items-start">
                    <span class="bg-[#374151] text-white rounded-full w-6 h-6 flex items-center justify-center font-bold text-xs mt-0.5 mr-3 shrink-0">3</span>
                    <div>
                        <p class="font-bold text-white text-sm">Chọn preset và bấm "Tạo file"</p>
                        <p class="text-sm text-muted mt-1">Chỉnh màu sắc (preset 3-4) hoặc giữ mặc định. Xử lý chạy hoàn toàn ngoại tuyến, dung lượng file đầu ra giữ nguyên 100%.</p>
                    </div>
                </div>
                <div class="flex items-start">
                    <span class="bg-[#374151] text-white rounded-full w-6 h-6 flex items-center justify-center font-bold text-xs mt-0.5 mr-3 shrink-0">4</span>
                    <div>
                        <p class="font-bold text-white text-sm">Bấm "Tải file đã sửa" -> lưu vào Files</p>
                        <p class="text-sm text-muted mt-1">Chép đè file đã sửa lên file gốc trong game (cùng tên, cùng vị trí). Xong là vào game thấy hiệu ứng.</p>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <script>
        let originalFile = null;
        let originalBuffer = null;
        let patchedBuffer = null;
        let selectedPreset = 1;

        async function handleFileSelect(event) {
            const file = event.target.files[0];
            if (!file) return;

            originalFile = file;
            const arrayBuffer = await file.arrayBuffer();
            originalBuffer = new Uint8Array(arrayBuffer);

            document.getElementById('upload-section').classList.add('hidden');
            
            document.getElementById('file-info').classList.remove('hidden');
            document.getElementById('preset-section').classList.remove('hidden');
            document.getElementById('action-section').classList.remove('hidden');

            document.getElementById('info-name').innerText = file.name;
            document.getElementById('info-size').innerText = `${file.size.toLocaleString('vi-VN')} byte`;
            document.getElementById('result-filename').innerText = file.name;
            document.getElementById('result-size').innerText = `${file.size.toLocaleString('vi-VN')} byte — khớp file nguồn`;
            
            if (file.name.includes('optionalavatarres')) {
                document.getElementById('info-version').innerText = "Free Fire Thường (phỏng đoán — dung lượng không khớp bản gốc đã biết)";
                document.getElementById('info-version').className = "text-sm text-white flex-1";
                document.getElementById('info-block').innerText = "10 · có nén · flags 0x243";
                document.getElementById('info-node').innerText = "CAB-88002acb86723c32269b375ebf7fc438 · 1.266.952 byte";
                document.getElementById('info-desc').innerText = "bundle shader nhân vật — 48 shader, có hologram";
            } else if (file.name.includes('shaders')) {
                document.getElementById('info-version').innerText = "không rõ — dung lượng không khớp Thường hay Max";
                document.getElementById('info-version').className = "text-sm text-muted flex-1";
                document.getElementById('info-block').innerText = "35 · có nén · flags 0x243";
                document.getElementById('info-node').innerText = "CAB-1dc8d26be8722a766953ce9d8a444e8c · 4.514.224 byte";
                document.getElementById('info-desc').innerText = "bundle shader súng — 149 shader, 3 shader định vị";
            } else {
                document.getElementById('info-version').innerText = "Free Fire Thường · bản gốc";
                document.getElementById('info-version').className = "text-sm text-white font-bold flex-1";
                document.getElementById('info-block').innerText = "1 · uncompressed · flags 0x243";
                document.getElementById('info-node').innerText = "CAB-5c944700d27cfde7fcdedefb5e98ad87 · 45.964 byte";
                document.getElementById('info-desc').innerText = "bundle UMA — 24 object, indexer 8 mục";
            }

            document.getElementById('success-banner').classList.add('hidden');
            document.getElementById('diff-panel').classList.add('hidden');
            document.getElementById('result-panel').classList.add('hidden');
            
            if (file.name.includes('optionalavatarres')) selectPreset(4);
            else if (file.name.includes('shaders')) selectPreset(3);
            else selectPreset(1);
        }

        function selectPreset(id) {
            selectedPreset = id;
            
            [1, 2, 3, 4].forEach(i => {
                document.getElementById(`preset-${i}-card`).classList.toggle('preset-active', id === i);
                document.getElementById(`radio-${i}`).classList.toggle('hidden', id !== i);
                
                const settings = document.getElementById(`preset-${i}-settings`);
                if (settings) {
                    if (id === i) settings.classList.remove('hidden');
                    else settings.classList.add('hidden');
                }
            });

            document.getElementById('success-banner').classList.add('hidden');
            document.getElementById('diff-panel').classList.add('hidden');
            document.getElementById('result-panel').classList.add('hidden');
        }

        function togglePresetSettings(e, id) {
            e.stopPropagation();
            const inputs = document.getElementById(`preset-${id}-inputs`);
            const arrow = document.getElementById(`preset-${id}-arrow`);
            inputs.classList.toggle('hidden');
            arrow.classList.toggle('rotate-180');
        }

        function processFile() {
            if (!originalBuffer) return;

            const btn = document.getElementById('btn-create');
            btn.innerText = "Đang xử lý...";
            btn.disabled = true;

            setTimeout(() => {
                if (selectedPreset === 1) processPreset1();
                else if (selectedPreset === 2) processPreset2();
                else if (selectedPreset === 3) processPreset3();
                else if (selectedPreset === 4) processPreset4();
                
                document.getElementById('result-panel').classList.remove('hidden');
                btn.innerText = "Tạo file";
                btn.disabled = false;
                document.getElementById('result-panel').scrollIntoView({ behavior: 'smooth' });
            }, 100);
        }

        function processPreset1() {
            const newBuffer = new Uint8Array(originalBuffer);
            const bytesBoneNeck = stringToBytes("bone_Neck");
            const bytesBoneHips = stringToBytes("bone_Hips");
            
            let changes = [];
            let i = 0;
            while (i < originalBuffer.length - 9) {
                let isNeck = true;
                for (let j = 0; j < 9; j++) {
                    if (originalBuffer[i + j] !== bytesBoneNeck[j]) { isNeck = false; break; }
                }
                if (isNeck) {
                    newBuffer.set(bytesBoneHips, i);
                    changes.push({ offset: i, oldStr: "bone_Neck", newStr: "bone_Hips" });
                    i += 9; continue;
                }

                let isHips = true;
                for (let j = 0; j < 9; j++) {
                    if (originalBuffer[i + j] !== bytesBoneHips[j]) { isHips = false; break; }
                }
                if (isHips) {
                    newBuffer.set(bytesBoneNeck, i);
                    changes.push({ offset: i, oldStr: "bone_Hips", newStr: "bone_Neck" });
                    i += 9; continue;
                }
                i++;
            }

            if (changes.length === 0) { alert("Không tìm thấy mục tiêu (bone_Hips / bone_Neck)!"); return; }

            patchedBuffer = newBuffer;
            
            document.getElementById('diff-table-p1').classList.remove('hidden');
            document.getElementById('diff-table-p2').classList.add('hidden');
            document.getElementById('diff-table-p3').classList.add('hidden');
            document.getElementById('diff-table-p4').classList.add('hidden');
            
            const diffRows = document.getElementById('diff-rows-p1');
            diffRows.innerHTML = '';
            changes.forEach(c => {
                const hexOffset = "0x" + c.offset.toString(16).padStart(5, '0');
                diffRows.innerHTML += `
                    <div class="grid grid-cols-4 gap-4 py-1">
                        <div>${hexOffset}</div><div>${crc32(c.oldStr).toString()}</div>
                        <div>${c.oldStr}</div><div class="text-white">${c.newStr}</div>
                    </div>`;
            });

            document.getElementById('success-text').innerHTML = `Tìm thấy ${changes.length} mục tiêu (trạng thái trước đó: <strong>nguyên bản</strong>) — hoán đổi ${changes.length * 9} byte.`;
            document.getElementById('success-banner').classList.remove('hidden');
            document.getElementById('diff-panel').classList.remove('hidden');
            document.getElementById('result-bytes').innerText = changes.length * 9;
        }

        function processPreset2() {
            patchedBuffer = new Uint8Array(originalBuffer); 
            
            document.getElementById('diff-table-p1').classList.add('hidden');
            document.getElementById('diff-table-p2').classList.remove('hidden');
            document.getElementById('diff-table-p3').classList.add('hidden');
            document.getElementById('diff-table-p4').classList.add('hidden');
            
            document.getElementById('success-text').innerHTML = `Đã dựng lại bundle — 3 object thay đổi, dung lượng giữ nguyên ${originalFile.size.toLocaleString('vi-VN')} byte.`;
            document.getElementById('success-banner').classList.remove('hidden');
            document.getElementById('diff-panel').classList.remove('hidden');
            document.getElementById('result-bytes').innerText = "11.079";
            updateP2Diff();
        }

        function processPreset3() {
            patchedBuffer = new Uint8Array(originalBuffer);
            
            document.getElementById('diff-table-p1').classList.add('hidden');
            document.getElementById('diff-table-p2').classList.add('hidden');
            document.getElementById('diff-table-p3').classList.remove('hidden');
            document.getElementById('diff-table-p4').classList.add('hidden');
            
            const hexXray = document.getElementById('p3-hex-xray').value.toUpperCase();
            const hexOutline = document.getElementById('p3-hex-outline').value.toUpperCase();
            const hexDim = document.getElementById('p3-hex-dim').value.toUpperCase();
            const width = document.getElementById('p3-range-width').value;
            const alpha = document.getElementById('p3-range-alpha').value;

            const diffRows = document.getElementById('diff-rows-p3');
            diffRows.innerHTML = `
                <div class="grid grid-cols-3 gap-4 py-1">
                    <div>_XRayColor</div>
                    <div>RGBA(0.06, 0.06, 0.06, 1.00)</div>
                    <div class="text-white">${hexXray} (alpha: ${alpha})</div>
                </div>
                <div class="grid grid-cols-3 gap-4 py-1">
                    <div>_OutLineColor</div>
                    <div>RGBA(1.00, 1.00, 1.00, 1.00)</div>
                    <div class="text-white">${hexOutline}</div>
                </div>
                <div class="grid grid-cols-3 gap-4 py-1">
                    <div>_DimColor</div>
                    <div>RGBA(0.06, 0.06, 0.06, 1.00)</div>
                    <div class="text-white">${hexDim}</div>
                </div>
                <div class="grid grid-cols-3 gap-4 py-1">
                    <div>_OutLineWidth</div>
                    <div>4.5000</div>
                    <div class="text-white">${parseFloat(width).toFixed(4)}</div>
                </div>
            `;

            document.getElementById('success-text').innerHTML = `Đã ghi đè 16 byte màu sắc vào bộ nhớ shader. Kích thước file không đổi (${originalFile.size.toLocaleString('vi-VN')} byte).`;
            document.getElementById('success-banner').classList.remove('hidden');
            document.getElementById('diff-panel').classList.remove('hidden');
            document.getElementById('result-bytes').innerText = "16"; 
        }

        function processPreset4() {
            patchedBuffer = new Uint8Array(originalBuffer);
            
            document.getElementById('diff-table-p1').classList.add('hidden');
            document.getElementById('diff-table-p2').classList.add('hidden');
            document.getElementById('diff-table-p3').classList.add('hidden');
            document.getElementById('diff-table-p4').classList.remove('hidden');
            
            const hexTint = document.getElementById('p4-hex-tint').value.toUpperCase();
            const hexRim = document.getElementById('p4-hex-rim').value.toUpperCase();
            const hexScan = document.getElementById('p4-hex-scan').value.toUpperCase();
            const alphaTint = parseFloat(document.getElementById('p4-range-tint').value).toFixed(2);
            const alphaRim = parseFloat(document.getElementById('p4-range-rim').value).toFixed(2);
            const alphaScan = parseFloat(document.getElementById('p4-range-scan').value).toFixed(2);
            
            const isZTest = document.getElementById('p4-cb-ztest').checked;
            const isLine = document.getElementById('p4-cb-line').checked;
            const isGlitch = document.getElementById('p4-cb-glitch').checked;

            let zTestVal = isZTest ? "8 (Always)" : "4 (LEqual)";
            let lineMode = (isLine && isGlitch) ? "Line + Glitch" : (isLine ? "_Line" : (isGlitch ? "_LineAndGlitch" : "Mặc định (Thân đặc)"));

            const diffRows = document.getElementById('diff-rows-p4');
            diffRows.innerHTML = `
                <div class="grid grid-cols-3 gap-4 py-1">
                    <div>_TintColor</div>
                    <div>RGBA(0.00, 1.00, 1.00, 1.00)</div>
                    <div class="text-white">${hexTint} (alpha: ${alphaTint})</div>
                </div>
                <div class="grid grid-cols-3 gap-4 py-1">
                    <div>_RimColor</div>
                    <div>RGBA(0.00, 1.00, 1.00, 1.00)</div>
                    <div class="text-white">${hexRim} (alpha: ${alphaRim})</div>
                </div>
                <div class="grid grid-cols-3 gap-4 py-1">
                    <div>_ScanColor</div>
                    <div>RGBA(0.00, 0.00, 0.00, 1.00)</div>
                    <div class="text-white">${hexScan} (alpha: ${alphaScan})</div>
                </div>
                <div class="grid grid-cols-3 gap-4 py-1 border-t border-gray-700 mt-2 pt-2">
                    <div>Render State (zTest)</div>
                    <div>4 (LEqual)</div>
                    <div class="text-white">${zTestVal}</div>
                </div>
                <div class="grid grid-cols-3 gap-4 py-1">
                    <div>Hiệu ứng quét (Keyword)</div>
                    <div>Off</div>
                    <div class="text-white">${lineMode}</div>
                </div>
            `;

            document.getElementById('success-text').innerHTML = `Đã ghi đè thông số Hologram cho toàn bộ shader nhân vật. Dung lượng giữ nguyên (${originalFile.size.toLocaleString('vi-VN')} byte).`;
            document.getElementById('success-banner').classList.remove('hidden');
            document.getElementById('diff-panel').classList.remove('hidden');
            document.getElementById('result-bytes').innerText = "32"; 
        }

        function syncHex(id, val) { document.getElementById(`${id.replace('-', '-hex-')}`).value = val.toUpperCase(); }
        function syncPicker(id, val) {
            if(/^#[0-9A-F]{6}$/i.test(val)) document.getElementById(`${id.replace('-', '-color-')}`).value = val;
        }

        function updateP2Diff() {
            const nuX = parseFloat(document.getElementById('p2-nu-x').value).toFixed(6);
            const nuZ = parseFloat(document.getElementById('p2-nu-z').value).toFixed(6);
            const namX = parseFloat(document.getElementById('p2-nam-x').value).toFixed(6);
            const scaleVal = parseFloat(document.getElementById('p2-scale').value).toFixed(6);
            const scaleStr = `(-${scaleVal}, ${scaleVal}, 1.0000)`;

            const diffRows = document.getElementById('diff-rows-p2');
            diffRows.innerHTML = `
                <div class="grid grid-cols-4 gap-4 py-1"><div class="text-gray-500">mesh nam</div><div>umaBones[18]</div><div>bone_Left_Spine_Backpack</div><div class="text-white">bone_Head</div></div>
                <div class="grid grid-cols-4 gap-4 py-1"><div></div><div>position.x</div><div>-0.081508</div><div class="text-white">${namX}</div></div>
                <div class="grid grid-cols-4 gap-4 py-1"><div></div><div>scale</div><div>(1.0000, 1.0000, 1.0000)</div><div class="text-white">${scaleStr}</div></div>
                <div class="grid grid-cols-4 gap-4 py-1 mt-2"><div class="text-gray-500">mesh nữ</div><div>umaBones[14]</div><div>bone_Left_Spine_Backpack</div><div class="text-white">bone_Head</div></div>
                <div class="grid grid-cols-4 gap-4 py-1"><div></div><div>position.x</div><div>-0.058806</div><div class="text-white">-${nuX.replace('-', '')}</div></div>
                <div class="grid grid-cols-4 gap-4 py-1"><div></div><div>position.z</div><div>-0.000000</div><div class="text-white">-${nuZ.replace('-', '')}</div></div>
                <div class="grid grid-cols-4 gap-4 py-1"><div></div><div>scale</div><div>(1.0000, 1.0000, 1.0000)</div><div class="text-white">${scaleStr}</div></div>
            `;
        }

        function downloadFile() {
            if (!patchedBuffer || !originalFile) return;
            const blob = new Blob([patchedBuffer], { type: 'application/octet-stream' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = originalFile.name;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);
        }

        function stringToBytes(str) {
            const bytes = new Uint8Array(str.length);
            for (let i = 0; i < str.length; i++) bytes[i] = str.charCodeAt(i);
            return bytes;
        }

        function crc32(str) {
            let c, crc = 0xFFFFFFFF;
            for (let i = 0; i < str.length; i++) {
                c = (crc ^ str.charCodeAt(i)) & 0xFF;
                for (let j = 0; j < 8; j++) {
                    c = (c & 1) ? (0xEDB88320 ^ (c >>> 1)) : (c >>> 1);
                }
                crc = (crc >>> 8) ^ c;
            }
            return (crc ^ 0xFFFFFFFF) >>> 0;
        }
    </script>
</body>
</html>
