# apps-for-tradeconst express = require('express');
const http = require('http');
const WebSocket = require('ws');

const app = express();
const server = http.createServer(app);
const wss = new WebSocket.Server({ server });

app.use(express.json());

// Mock database for portfolio
let portfolio = { balance: 10000, assets: [] };

// Endpoint to place an "order"
app.post('/api/trade', (req, res) => {
    const { symbol, amount, type } = req.body;
    console.log(`Order Received: ${type} ${amount} of ${symbol}`);
    
    // Logic for updating portfolio would go here
    res.status(200).json({ status: "Success", orderId: Math.random().toString(36).substr(2, 9) });
});

// WebSocket for real-time price updates
wss.on('connection', (ws) => {
    console.log('Client connected to live prices');
    
    const interval = setInterval(() => {
        const priceUpdate = {
            symbol: 'BTC/USD',
            price: (60000 + (Math.random() * 100 - 50)).toFixed(2),
            timestamp: new Date().toLocaleTimeString()
        };
        ws.send(JSON.stringify(priceUpdate));
    }, 1000); // Sends price every second

    ws.on('close', () => clearInterval(interval));
});

server.listen(3000, () => console.log('Trading Server running on port 3000'));
