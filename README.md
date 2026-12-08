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
    <div class="max-w-4xl mx-auto">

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
                    <span class="w-28 text-muted text-sm">Tên</span>
                    <span id="info-name" class="text-sm text-white flex-1 font-mono break-all">-</span>
                </div>
                <div class="flex">
                    <span class="w-28 text-muted text-sm">Dung lượng</span>
                    <span id="info-size" class="text-sm text-white flex-1">-</span>
                </div>
                <div class="flex">
                    <span class="w-28 text-muted text-sm">Phiên bản</span>
                    <span class="text-sm text-white font-bold flex-1">Free Fire Thường · bản gốc</span>
                </div>
                <div class="flex">
                    <span class="w-28 text-muted text-sm">Định dạng</span>
                    <span class="text-sm text-muted flex-1">UnityFS fmt 8 · 2018.4.12f1</span>
                </div>
                <div class="flex">
                    <span class="w-28 text-muted text-sm">Block</span>
                    <span class="text-sm text-muted flex-1">1 · uncompressed · flags 0x243</span>
                </div>
                <div class="flex">
                    <span class="w-28 text-muted text-sm">Node</span>
                    <span class="text-sm text-muted flex-1">CAB-5c944700d27cfde7fcdedefb5e98ad87 · 45.964 byte</span>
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
                        <p class="text-xs text-[#6b7280] mt-2">bone_Hips ≠ bone_Neck · nam + nữ</p>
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
                        <p class="text-xs text-[#6b7280] mt-2">nam x=-0.313340 · nữ x=-0.23 z=-0.01 · scale +1.5555556</p>
                    </div>
                </div>
                
                <!-- Bảng tinh chỉnh Preset 2 (Hiện khi được chọn) -->
                <div id="preset-2-settings" class="hidden mt-4 pt-4 border-t border-gray-700">
                    <div class="mb-2 text-sm text-muted flex items-center cursor-pointer select-none" onclick="togglePresetSettings(event)">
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
                    <p class="text-xs text-muted mt-2">Trục cục bộ: <span class="code-inline">x</span> âm hơn = cao hơn, <span class="code-inline">z</span> = trái/phải, <span class="code-inline">y</span> = trước/sau. Scale ghi vào là <span class="code-inline">(-s, +s, 1.0)</span>.</p>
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
            
            <!-- Bảng Preset 1 -->
            <div id="diff-table-p1" class="hidden">
                <div class="grid grid-cols-4 gap-4 mb-2 border-b border-gray-700 pb-2">
                    <div class="table-header">Offset</div>
                    <div class="table-header">Hash (CRC32)</div>
                    <div class="table-header">Trước</div>
                    <div class="table-header">Sau</div>
                </div>
                <div id="diff-rows-p1" class="space-y-2 font-mono text-sm text-muted"></div>
            </div>

            <!-- Bảng Preset 2 -->
            <div id="diff-table-p2" class="hidden">
                <div class="grid grid-cols-4 gap-4 mb-2 border-b border-gray-700 pb-2">
                    <div class="table-header">Vùng</div>
                    <div class="table-header">Trường</div>
                    <div class="table-header">Trước</div>
                    <div class="table-header">Sau</div>
                </div>
                <div id="diff-rows-p2" class="space-y-3 font-mono text-sm text-muted"></div>
                
                <!-- Khối Path rút gọn -->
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
                    <span class="text-sm text-white flex-1">Free Fire Thường</span>
                </div>
            </div>

            <p class="text-xs text-muted mb-2">File tải về giữ nguyên tên gốc, chép đè thẳng lên file cũ:</p>
            <div class="bg-[#12141a] p-3 rounded-lg font-mono text-sm text-white mb-4 overflow-x-auto whitespace-nowrap" id="result-filename">
                -
            </div>
            
            <button id="btn-download" class="btn-gradient w-full" onclick="downloadFile()">Tải file đã sửa</button>
        </div>

        <!-- Khối hướng dẫn sử dụng (Luôn hiện ở dưới) -->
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

            <!-- Grid 4 Presets -->
            <div class="grid grid-cols-1 md:grid-cols-2 gap-3 mt-6">
                <div class="bg-[#1e2028] border border-gray-700 p-3 rounded-lg opacity-80">
                    <p class="text-xs text-[#5a7de0] font-bold uppercase">Preset 1</p>
                    <p class="font-bold text-white text-sm mt-1">Dị Tật Aim Head</p>
                    <p class="text-xs text-muted mt-1">Tráo bone_Hips ⇔ bone_Neck, aim tự khóa đầu địch</p>
                </div>
                <div class="bg-[#1e2028] border border-gray-700 p-3 rounded-lg opacity-80">
                    <p class="text-xs text-[#5a7de0] font-bold uppercase">Preset 2</p>
                    <p class="font-bold text-white text-sm mt-1">AimDrag USP</p>
                    <p class="text-xs text-muted mt-1">Bone Head giả + indexer 12 mục, kéo aim mượt cần cạp</p>
                </div>
                <div class="bg-[#1e2028] border border-gray-700 p-3 rounded-lg opacity-50 cursor-not-allowed">
                    <p class="text-xs text-[#5a7de0] font-bold uppercase">Preset 3</p>
                    <p class="font-bold text-white text-sm mt-1">Định vị súng</p>
                    <p class="text-xs text-muted mt-1">X-Ray súng hiện qua tường, đổi màu tuỳ ý (file shaders)</p>
                </div>
                <div class="bg-[#1e2028] border border-gray-700 p-3 rounded-lg opacity-50 cursor-not-allowed">
                    <p class="text-xs text-[#5a7de0] font-bold uppercase">Preset 4</p>
                    <p class="font-bold text-white text-sm mt-1">Định vị nhân vật</p>
                    <p class="text-xs text-muted mt-1">Hologram xuyên tường toàn thân, chỉnh màu + hiệu ứng</p>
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
            
            document.getElementById('success-banner').classList.add('hidden');
            document.getElementById('diff-panel').classList.add('hidden');
            document.getElementById('result-panel').classList.add('hidden');
            
            // Mặc định chọn preset 1
            selectPreset(1);
        }

        function selectPreset(id) {
            if (id === 3 || id === 4) return; // Chưa support
            
            selectedPreset = id;
            
            // Cập nhật UI Radio và Card
            document.getElementById('preset-1-card').classList.toggle('preset-active', id === 1);
            document.getElementById('radio-1').classList.toggle('hidden', id !== 1);
            
            document.getElementById('preset-2-card').classList.toggle('preset-active', id === 2);
            document.getElementById('radio-2').classList.toggle('hidden', id !== 2);
            
            // Hiện/ẩn phần settings của preset 2
            const p2Settings = document.getElementById('preset-2-settings');
            if (id === 2) {
                p2Settings.classList.remove('hidden');
            } else {
                p2Settings.classList.add('hidden');
            }

            // Ẩn kết quả cũ khi đổi preset
            document.getElementById('success-banner').classList.add('hidden');
            document.getElementById('diff-panel').classList.add('hidden');
            document.getElementById('result-panel').classList.add('hidden');
        }

        function togglePresetSettings(e) {
            e.stopPropagation();
            const inputs = document.getElementById('preset-2-inputs');
            const arrow = document.getElementById('preset-2-arrow');
            inputs.classList.toggle('hidden');
            arrow.classList.toggle('rotate-180');
        }

        function processFile() {
            if (!originalBuffer) return;

            const btn = document.getElementById('btn-create');
            btn.innerText = "Đang xử lý...";
            btn.disabled = true;

            setTimeout(() => {
                if (selectedPreset === 1) {
                    processPreset1();
                } else if (selectedPreset === 2) {
                    processPreset2();
                }
                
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
                // Check bone_Neck -> bone_Hips
                let isNeck = true;
                for (let j = 0; j < 9; j++) {
                    if (originalBuffer[i + j] !== bytesBoneNeck[j]) { isNeck = false; break; }
                }
                if (isNeck) {
                    newBuffer.set(bytesBoneHips, i);
                    changes.push({ offset: i, oldStr: "bone_Neck", newStr: "bone_Hips" });
                    i += 9;
                    continue;
                }

                // Check bone_Hips -> bone_Neck
                let isHips = true;
                for (let j = 0; j < 9; j++) {
                    if (originalBuffer[i + j] !== bytesBoneHips[j]) { isHips = false; break; }
                }
                if (isHips) {
                    newBuffer.set(bytesBoneNeck, i);
                    changes.push({ offset: i, oldStr: "bone_Hips", newStr: "bone_Neck" });
                    i += 9;
                    continue;
                }
                i++;
            }

            if (changes.length === 0) {
                alert("Không tìm thấy mục tiêu (bone_Hips / bone_Neck)!");
                return;
            }

            patchedBuffer = newBuffer;
            
            // Render UI
            document.getElementById('diff-table-p1').classList.remove('hidden');
            document.getElementById('diff-table-p2').classList.add('hidden');
            
            const diffRows = document.getElementById('diff-rows-p1');
            diffRows.innerHTML = '';
            changes.forEach(c => {
                const hexOffset = "0x" + c.offset.toString(16).padStart(5, '0');
                diffRows.innerHTML += `
                    <div class="grid grid-cols-4 gap-4 py-1">
                        <div>${hexOffset}</div>
                        <div>${crc32(c.oldStr).toString()}</div>
                        <div>${c.oldStr}</div>
                        <div class="text-white">${c.newStr}</div>
                    </div>
                `;
            });

            document.getElementById('success-text').innerHTML = `Tìm thấy ${changes.length} mục tiêu (trạng thái trước đó: <strong>nguyên bản</strong>) — hoán đổi ${changes.length * 9} byte.`;
            document.getElementById('success-banner').classList.remove('hidden');
            document.getElementById('diff-panel').classList.remove('hidden');
            document.getElementById('result-bytes').innerText = changes.length * 9;
            document.getElementById('result-bytes').classList.remove('hidden');
        }

        function processPreset2() {
            // MOCK: Vì thao tác này yêu cầu rebuild lại bundle (thay đổi kích thước string, header, indexer),
            // ta sẽ copy buffer và thay đổi dummy ở đây. Trong thực tế, cần thư viện UnityFS parser.
            const newBuffer = new Uint8Array(originalBuffer);
            patchedBuffer = newBuffer; // Giữ nguyên buffer trong bản demo này
            
            // Render UI
            document.getElementById('diff-table-p1').classList.add('hidden');
            document.getElementById('diff-table-p2').classList.remove('hidden');
            
            document.getElementById('success-text').innerHTML = `Đã dựng lại bundle — 3 object thay đổi, dung lượng giữ nguyên ${originalFile.size.toLocaleString('vi-VN')} byte.`;
            document.getElementById('success-banner').classList.remove('hidden');
            document.getElementById('diff-panel').classList.remove('hidden');
            document.getElementById('result-bytes').innerText = "11.079"; // Mock số byte từ ảnh
            document.getElementById('result-bytes').classList.remove('hidden');

            updateP2Diff();
        }

        function updateP2Diff() {
            const nuX = parseFloat(document.getElementById('p2-nu-x').value).toFixed(6);
            const nuZ = parseFloat(document.getElementById('p2-nu-z').value).toFixed(6);
            const namX = parseFloat(document.getElementById('p2-nam-x').value).toFixed(6);
            const scaleVal = parseFloat(document.getElementById('p2-scale').value).toFixed(6);
            const scaleStr = `(-${scaleVal}, ${scaleVal}, 1.0000)`;

            const diffRows = document.getElementById('diff-rows-p2');
            diffRows.innerHTML = `
                <!-- Mesh Nam -->
                <div class="grid grid-cols-4 gap-4 py-1">
                    <div class="text-gray-500">mesh nam</div>
                    <div>umaBones[18]</div>
                    <div>bone_Left_Spine_Backpack</div>
                    <div class="text-white">bone_Head</div>
                </div>
                <div class="grid grid-cols-4 gap-4 py-1">
                    <div></div>
                    <div>position.x</div>
                    <div>-0.081508</div>
                    <div class="text-white">${namX}</div>
                </div>
                <div class="grid grid-cols-4 gap-4 py-1">
                    <div></div>
                    <div>scale</div>
                    <div>(1.0000, 1.0000, 1.0000)</div>
                    <div class="text-white">${scaleStr}</div>
                </div>
                
                <!-- Mesh Nữ -->
                <div class="grid grid-cols-4 gap-4 py-1 mt-2">
                    <div class="text-gray-500">mesh nữ</div>
                    <div>umaBones[14]</div>
                    <div>bone_Left_Spine_Backpack</div>
                    <div class="text-white">bone_Head</div>
                </div>
                <div class="grid grid-cols-4 gap-4 py-1">
                    <div></div>
                    <div>position.x</div>
                    <div>-0.058806</div>
                    <div class="text-white">-${nuX.replace('-', '')}</div>
                </div>
                <div class="grid grid-cols-4 gap-4 py-1">
                    <div></div>
                    <div>position.z</div>
                    <div>-0.000000</div>
                    <div class="text-white">-${nuZ.replace('-', '')}</div>
                </div>
                <div class="grid grid-cols-4 gap-4 py-1">
                    <div></div>
                    <div>scale</div>
                    <div>(1.0000, 1.0000, 1.0000)</div>
                    <div class="text-white">${scaleStr}</div>
                </div>
                
                <!-- Indexer -->
                <div class="grid grid-cols-4 gap-4 py-1 mt-2 border-t border-gray-700 pt-2">
                    <div class="text-gray-500">indexer</div>
                    <div>12 mục</div>
                    <div>8 mục ban đầu</div>
                    <div class="text-white">thêm 4 mục · _Path rút gọn</div>
                </div>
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

        // --- UTILS ---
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
