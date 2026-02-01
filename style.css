function calculate() {
    const h = parseFloat(document.getElementById('h').value);
    const w = parseFloat(document.getElementById('w').value);
    const l = parseFloat(document.getElementById('l').value);
    const pricePerFt = parseFloat(document.getElementById('price').value);
    const divisor = parseFloat(document.getElementById('unit').value);
    
    if (h > 0 && w > 0 && l > 0) {
        const bf = (h * w * l) / divisor;
        let resultHTML = bf.toFixed(2) + " <span>bd ft</span>";
        
        // If a price is entered, calculate the total cost
        if (pricePerFt > 0) {
            const totalCost = bf * pricePerFt;
            resultHTML += "<div style='font-size: 0.6em; color: #27ae60; margin-top: 10px;'>Total Cost: $" + totalCost.toFixed(2) + "</div>";
        }
        
        document.getElementById('result').innerHTML = resultHTML;
    } else {
        document.getElementById('result').innerHTML = "<span style='color: #e74c3c; font-size: 1em;'>Enter positive numbers</span>";
    }
}