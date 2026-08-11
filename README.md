<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CopyPaste by Hemanth - Quick Form Filler</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 100%;
            width: 100%;
            margin: 0;
            background: white;
            border-radius: 0;
            box-shadow: none;
            overflow: hidden;
            min-height: 100vh;
        }

        .header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 30px;
            text-align: center;
        }

        .logo {
            display: inline-block;
            width: 60px;
            height: 60px;
            background: white;
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 32px;
            font-weight: bold;
            color: #667eea;
            margin-bottom: 15px;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
        }

        .header h1 {
            font-size: 28px;
            margin-bottom: 8px;
        }

        .header p {
            font-size: 14px;
            opacity: 0.9;
        }

        .content {
            padding: 30px 60px;
            flex: 1;
        }

        .session-manager {
            display: flex;
            gap: 10px;
            margin-bottom: 30px;
            flex-wrap: wrap;
            background: #f8f9fa;
            padding: 20px;
            border-radius: 8px;
        }

        .session-manager input {
            flex: 1;
            min-width: 200px;
            padding: 10px 15px;
            border: 2px solid #e0e0e0;
            border-radius: 6px;
            font-size: 14px;
        }

        .session-manager input:focus {
            outline: none;
            border-color: #667eea;
        }

        .btn {
            padding: 10px 20px;
            border: none;
            border-radius: 6px;
            font-size: 14px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            white-space: nowrap;
        }

        .btn-primary {
            background: #667eea;
            color: white;
        }

        .btn-primary:hover {
            background: #5568d3;
        }

        .btn-success {
            background: #51cf66;
            color: white;
        }

        .btn-success:hover {
            background: #40c057;
        }

        .btn-secondary {
            background: #f0f0f0;
            color: #333;
            border: 1px solid #ddd;
        }

        .btn-secondary:hover {
            background: #e0e0e0;
        }

        .btn-small {
            padding: 6px 12px;
            font-size: 12px;
        }

        .controls {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
            flex-wrap: wrap;
        }

        .table-wrapper {
            overflow-x: auto;
            margin-bottom: 30px;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            background: white;
        }

        th {
            background: #f8f9fa;
            padding: 12px;
            text-align: left;
            font-weight: 600;
            color: #333;
            border-bottom: 2px solid #e0e0e0;
            font-size: 14px;
        }

        td {
            padding: 12px;
            border-bottom: 1px solid #e0e0e0;
        }

        .input-cell {
            display: flex;
            gap: 8px;
            align-items: center;
        }

        .input-cell input {
            flex: 1;
            padding: 8px 12px;
            border: 2px solid #e0e0e0;
            border-radius: 4px;
            font-size: 14px;
            min-width: 150px;
        }

        .input-cell input:focus {
            outline: none;
            border-color: #667eea;
        }

        .copy-btn {
            padding: 6px 10px;
            background: #888888;
            color: white;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            font-size: 12px;
            font-weight: 600;
        }

        .copy-btn:hover {
            background: #777777;
        }

        .delete-row-btn {
            padding: 6px 10px;
            background: #ff6b6b;
            color: white;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            font-size: 12px;
        }

        .delete-row-btn:hover {
            background: #ee5a52;
        }

        .add-col-btn {
            padding: 6px 8px;
            background: #667eea;
            color: white;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            font-size: 12px;
            font-weight: 600;
        }

        .add-col-btn:hover {
            background: #5568d3;
        }

        .add-col-btn:disabled {
            background: #ccc;
            cursor: not-allowed;
        }

        .column-count {
            font-size: 11px;
            color: #999;
            margin-top: 3px;
        }

        .empty-state {
            text-align: center;
            padding: 40px;
            color: #999;
        }

        .notification {
            position: fixed;
            bottom: 20px;
            right: 20px;
            background: #51cf66;
            color: white;
            padding: 15px 20px;
            border-radius: 6px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
            font-size: 14px;
            animation: slideIn 0.3s ease;
            z-index: 10000;
        }

        @keyframes slideIn {
            from {
                transform: translateX(400px);
                opacity: 0;
            }
            to {
                transform: translateX(0);
                opacity: 1;
            }
        }

        .notification.error {
            background: #ff6b6b;
        }

        .footer {
            text-align: center;
            padding: 20px;
            background: #f8f9fa;
            color: #666;
            font-size: 13px;
            border-top: 1px solid #e0e0e0;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <div class="logo">CP</div>
            <h1>CopyPaste by Hemanth</h1>
            <p>Quick form filler for fast data entry</p>
        </div>

        <div class="content">
            <div class="controls">
                <button class="btn btn-primary" onclick="addRow()">➕ Add Row</button>
                <button class="btn btn-secondary" onclick="clearAll()">🗑️ Clear All</button>
                <button class="btn btn-secondary" onclick="downloadCSV()">📥 Download CSV</button>
            </div>

            <div class="table-wrapper">
                <table id="dataTable">
                    <thead>
                        <tr id="headerRow">
                            <th style="width: 40px;">Action</th>
                        </tr>
                    </thead>
                    <tbody id="tableBody">
                    </tbody>
                </table>
            </div>

            <div id="emptyState" class="empty-state">
                <p>👋 Click <strong>"Add Row"</strong> to start</p>
            </div>
        </div>

        <div class="footer">
            💾 Data stored locally for 24 hours | 🚀 Fast & Simple
        </div>
    </div>

    <script>
        const MAX_COLUMNS = 6;
        let currentSession = null;
        let tableData = {};

        function generateSessionCode() {
            return 'CP-' + Math.random().toString(36).substr(2, 9).toUpperCase();
        }

        function newSession() {
            currentSession = generateSessionCode();
            tableData = {};
            const rowId = 'row_' + Date.now();
            tableData[rowId] = { 'col_0': '', 'col_1': '' };
            sessionStorage.setItem('currentSession', currentSession);
            localStorage.setItem('session_' + currentSession, JSON.stringify(tableData));
            renderTable();
        }

        function renderTable() {
            const rows = Object.keys(tableData);
            if (rows.length === 0) {
                document.getElementById('tableBody').innerHTML = '';
                document.getElementById('emptyState').style.display = 'block';
                return;
            }

            document.getElementById('emptyState').style.display = 'none';

            let maxCols = 0;
            rows.forEach(r => {
                const cnt = Object.keys(tableData[r]).length;
                if (cnt > maxCols) maxCols = cnt;
            });

            let header = '<th style="width: 40px;">Action</th>';
            for (let i = 0; i < maxCols; i++) {
                header += `<th>Field ${i + 1}</th>`;
            }
            header += '<th style="width: 80px;">Add</th>';
            document.getElementById('headerRow').innerHTML = header;

            let body = '';
            rows.forEach(rId => {
                const colCount = Object.keys(tableData[rId]).length;
                body += `<tr><td><button class="delete-row-btn btn-small" onclick="deleteRow('${rId}')">×</button></td>`;

                for (let i = 0; i < colCount; i++) {
                    const val = tableData[rId][`col_${i}`] || '';
                    body += `<td>
                        <div class="input-cell">
                            <input type="text" value="${val.replace(/"/g, '&quot;')}"
                                onchange="updateCell('${rId}', 'col_${i}', this.value)">
                            <button class="copy-btn" onclick="copyCell('${rId}', 'col_${i}', this)">📋</button>
                        </div>
                    </td>`;
                }

                for (let i = colCount; i < maxCols; i++) {
                    body += '<td></td>';
                }

                const canAdd = colCount < MAX_COLUMNS;
                body += `<td>
                    <button class="add-col-btn" onclick="addColumn('${rId}')" ${canAdd ? '' : 'disabled'}>+ Col</button>
                    <div class="column-count">${colCount}/6</div>
                </td></tr>`;
            });

            document.getElementById('tableBody').innerHTML = body;
        }

        function addRow() {
            const rId = 'row_' + Date.now();
            tableData[rId] = { 'col_0': '', 'col_1': '' };
            renderTable();
            saveSession();
            showNotification('✅ Row added!');
        }

        function addColumn(rId) {
            const colCount = Object.keys(tableData[rId]).length;
            if (colCount >= MAX_COLUMNS) {
                showNotification('❌ Max 6 columns!', 'error');
                return;
            }
            tableData[rId][`col_${colCount}`] = '';
            renderTable();
            saveSession();
        }

        function deleteRow(rId) {
            delete tableData[rId];
            renderTable();
            saveSession();
        }

        function updateCell(rId, cId, val) {
            tableData[rId][cId] = val;
            saveSession();
        }

        function copyCell(rId, cId, btn) {
            const val = tableData[rId][cId];
            if (!val) {
                showNotification('⚠️ Empty field', 'error');
                return;
            }
            const ta = document.createElement('textarea');
            ta.value = val;
            document.body.appendChild(ta);
            ta.select();
            document.execCommand('copy');
            document.body.removeChild(ta);
            btn.textContent = '✓';
            setTimeout(() => btn.textContent = '📋', 2000);
            showNotification('✅ Copied!');
        }

        function clearAll() {
            if (confirm('Delete all data?')) {
                tableData = {};
                renderTable();
                saveSession();
                showNotification('✅ Cleared!');
            }
        }

        function downloadCSV() {
            if (Object.keys(tableData).length === 0) {
                showNotification('❌ No data', 'error');
                return;
            }
            const rows = Object.keys(tableData);
            let csv = 'Field 1,Field 2\n';
            rows.forEach(r => {
                csv += `${tableData[r]['col_0']},${tableData[r]['col_1']}\n`;
            });
            const link = document.createElement('a');
            link.href = 'data:text/csv,' + encodeURI(csv);
            link.download = `copypaste_${currentSession}.csv`;
            link.click();
        }

        function saveSession() {
            if (currentSession) {
                localStorage.setItem('session_' + currentSession, JSON.stringify(tableData));
            }
        }

        function showNotification(msg, type = 'success') {
            const div = document.createElement('div');
            div.className = 'notification' + (type === 'error' ? ' error' : '');
            div.textContent = msg;
            document.body.appendChild(div);
            setTimeout(() => div.remove(), 3000);
        }

        window.addEventListener('load', newSession);
    </script>
</body>
</html>
