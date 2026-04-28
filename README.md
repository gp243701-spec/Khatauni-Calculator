# Khatauni-Calculator (Manoj Gangwar)
Uttar Pradesh Khatauni Calculater
<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Manoj Gangwar - Khatauni Calculator</title>
    <style>
        body { font-family: 'Segoe UI', Arial, sans-serif; background-color: #f0f2f5; display: flex; justify-content: center; padding: 40px 20px; }
        .container { background: white; padding: 30px; border-radius: 12px; box-shadow: 0 10px 25px rgba(0,0,0,0.1); width: 100%; max-width: 1100px; }
        h2 { text-align: center; color: #b71c1c; margin-bottom: 30px; font-size: 24px; border-bottom: 2px solid #ffc107; padding-bottom: 10px; }
        .author-name { text-align: right; font-weight: bold; color: #34495e; margin-bottom: 10px; font-size: 0.9em; }
        table { width: 100%; border-collapse: collapse; margin-top: 10px; }
        th { background-color: #ffc107; color: #ff0000; padding: 18px; border: 1.5px solid #000; font-size: 1.3em; }
        td { border: 1.5px solid #000; padding: 15px; text-align: center; background-color: #dcedc8; font-weight: bold; color: #4b0082; font-size: 1.2em; }
        input { width: 90%; padding: 10px; border: 2px solid #ffc107; border-radius: 5px; font-size: 1.1em; text-align: center; outline: none; background: white; }
        input:focus { border-color: #ff9800; box-shadow: 0 0 8px rgba(255, 152, 0, 0.3); }
        .result-cell { min-height: 1.2em; }
    </style>
</head>
<body>

<div class="container">
    <div class="author-name">Manoj Gangwar</div>
    <h2>खतौनी रकबा विवरण कैलकुलेटर</h2>
    <table>
        <thead>
            <tr>
                <th>रकबा (हेक्टेयर में)</th>
                <th>बीगा</th>
                <th>एकड़</th>
                <th>वर्ग गज</th>
                <th>वर्ग मीटर</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>
                    <input type="number" id="hectare" step="0.0001" placeholder="यहाँ हेक्टेयर लिखें" oninput="convert()" autofocus>
                </td>
                <td id="bigha" class="result-cell">-</td>
                <td id="acre" class="result-cell">-</td>
                <td id="sqYard" class="result-cell">-</td>
                <td id="sqMeter" class="result-cell">-</td>
            </tr>
        </tbody>
    </table>
</div>

<script>
    function convert() {
        let h = parseFloat(document.getElementById('hectare').value);
        
        if (!isNaN(h) && h >= 0) {
            let bighaVal = (h * 270) / 16;
            let acreVal = bighaVal / 6;
            let sqYardVal = h * 107600;
            let sqMeterVal = h * 10000;

            document.getElementById('bigha').innerText = bighaVal.toFixed(4);
            document.getElementById('acre').innerText = acreVal.toFixed(4);
            document.getElementById('sqYard').innerText = sqYardVal.toFixed(4);
            document.getElementById('sqMeter').innerText = sqMeterVal.toFixed(4);
        } else {
            document.getElementById('bigha').innerText = "-";
            document.getElementById('acre').innerText = "-";
            document.getElementById('sqYard').innerText = "-";
            document.getElementById('sqMeter').innerText = "-";
        }
    }
</script>

</body>
</html>
