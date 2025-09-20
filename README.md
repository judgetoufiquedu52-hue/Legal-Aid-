# Legal-Aid-
Provides legal advice 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Legal Aid Chatbot</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #eef2f7;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      margin: 0;
    }
    .chat-container {
      width: 420px;
      background: white;
      border-radius: 12px;
      box-shadow: 0 4px 12px rgba(0,0,0,0.2);
      display: flex;
      flex-direction: column;
      overflow: hidden;
    }
    .chat-header {
      background: #0047ab;
      color: white;
      padding: 12px;
      text-align: center;
      font-size: 18px;
      font-weight: bold;
    }
    .messages {
      flex: 1;
      padding: 12px;
      overflow-y: auto;
      background: #f9fafc;
    }
    .message {
      margin: 8px 0;
      padding: 10px 14px;
      border-radius: 14px;
      max-width: 75%;
      position: relative;
      font-size: 14px;
    }
    .user {
      background: #d0e6ff;
      color: #003366;
      align-self: flex-end;
      border-bottom-right-radius: 2px;
    }
    .bot {
      background: #e6f4ea;
      color: #064d2d;
      align-self: flex-start;
      border-bottom-left-radius: 2px;
    }
    .timestamp {
      font-size: 10px;
      color: gray;
      margin-top: 2px;
    }
    .input-area {
      display: flex;
      border-top: 1px solid #ddd;
    }
    input {
      flex: 1;
      padding: 12px;
      border: none;
      outline: none;
      font-size: 14px;
    }
    button {
      padding: 12px;
      border: none;
      background: #0047ab;
      color: white;
      font-weight: bold;
      cursor: pointer;
    }
    button:hover {
      background: #003580;
    }
  </style>
</head>
<body>
  <div class="chat-container">
    <div class="chat-header">⚖️ Legal Aid Chatbot</div>
    <div class="messages" id="messages"></div>
    <div class="input-area">
      <input type="text" id="userInput" placeholder="Ask about legal aid..." onkeypress="if(event.key==='Enter'){sendMessage()}">
      <button onclick="sendMessage()">Send</button>
    </div>
  </div>

  <script>
    function sendMessage() {
      let input = document.getElementById("userInput");
      let message = input.value.trim();
      if (!message) return;

      addMessage("You", message, "user");
      input.value = "";

      // Bot response
      let response = getBotResponse(message);
      setTimeout(() => {
        addMessage("Bot", response, "bot");
      }, 600);
    }

    function addMessage(sender, text, type) {
      let messagesDiv = document.getElementById("messages");
      let div = document.createElement("div");
      div.className = "message " + type;
      div.innerHTML = `<strong>${sender}:</strong> ${text}<div class="timestamp">${getTime()}</div>`;
      messagesDiv.appendChild(div);
      messagesDiv.scrollTop = messagesDiv.scrollHeight;
    }

    function getTime() {
      let now = new Date();
      return now.toLocaleTimeString([], {hour: '2-digit', minute:'2-digit'});
    }

    function getBotResponse(input) {
      input = input.toLowerCase();

      if (input.includes("hello") || input.includes("hi")) 
        return "Hello! How can I assist you with legal aid today?";
      if (input.includes("legal aid")) 
        return "Legal Aid provides free legal services for people who cannot afford lawyers.";
      if (input.includes("apply")) 
        return "To apply for legal aid, visit your nearest District Legal Aid Office or call 16430 (toll free).";
      if (input.includes("contact")) 
        return "You can contact the National Legal Aid Services Organization (NLASO) at 16430 or visit their official website.";
      if (input.includes("mediation")) 
        return "Yes, mediation is available under the Legal Aid Act (2000, amended in 2025). It helps settle disputes quickly.";
      if (input.includes("services")) 
        return "Legal aid includes: free lawyers, mediation, advice, and court fee support for eligible persons.";
      if (input.includes("bye")) 
        return "Goodbye! Stay safe and know your rights.";

      return "Sorry, I don’t have information on that. Please ask about legal aid, applying, contact, mediation, or services.";
    }
  </script>
</body>
</html>
