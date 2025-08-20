<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Music Chatbot</title>
<style>
  body { font-family: Arial, sans-serif; background: #121212; color: #fff; text-align: center; padding: 20px;}
  input { padding: 10px; width: 70%; margin-top: 20px; }
  button { padding: 10px; }
  #chat { margin-top: 20px; max-height: 300px; overflow-y: auto; border: 1px solid #555; padding: 10px; }
  .user { color: #0af; }
  .bot { color: #fa0; }
</style>
</head>
<body>
<h1>Music Chatbot</h1>
<div id="chat"></div>
<input type="text" id="userInput" placeholder="Type a music idea (e.g., 'happy melody')" />
<button onclick="sendMessage()">Send</button>

<script>
// Simple chatbot logic
function sendMessage() {
    const input = document.getElementById("userInput").value.trim();
    if (!input) return;
    
    addMessage("user", input);
    document.getElementById("userInput").value = "";

    setTimeout(() => {
        const response = generateMusic(input);
        addMessage("bot", response.text);
        if(response.notes) playNotes(response.notes);
    }, 500);
}

function addMessage(sender, text) {
    const chat = document.getElementById("chat");
    const div = document.createElement("div");
    div.className = sender;
    div.textContent = (sender === "user" ? "You: " : "Bot: ") + text;
    chat.appendChild(div);
    chat.scrollTop = chat.scrollHeight;
}

// Generate simple melody based on input
function generateMusic(input) {
    let notes = [];
    if(input.toLowerCase().includes("happy")) {
        notes = [261.63, 329.63, 392.00, 523.25]; // C4, E4, G4, C5
        return { text: "Here’s a happy melody for you!", notes };
    } else if(input.toLowerCase().includes("sad")) {
        notes = [220.00, 261.63, 293.66, 349.23]; // A3, C4, D4, F4
        return { text: "Here’s a sad melody.", notes };
    } else {
        notes = [261.63, 293.66, 329.63, 349.23]; // Default melody
        return { text: "I created a melody based on your idea.", notes };
    }
}

// Play notes using Web Audio API
function playNotes(frequencies) {
    const context = new (window.AudioContext || window.webkitAudioContext)();
    let startTime = context.currentTime;
    frequencies.forEach(freq => {
        const oscillator = context.createOscillator();
        const gainNode = context.createGain();
        oscillator.connect(gainNode);
        gainNode.connect(context.destination);
        oscillator.type = 'sine';
        oscillator.frequency.value = freq;
        gainNode.gain.setValueAtTime(0.2, startTime);
        oscillator.start(startTime);
        oscillator.stop(startTime + 0.5);
        startTime += 0.5;
    });
}
</script>
</body>
</html>
