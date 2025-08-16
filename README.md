<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Sanjey's Professional Website</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://unpkg.com/axios/dist/axios.min.js"></script>
</head>
<body class="bg-gray-50 text-gray-800 font-sans">

  <!-- Navbar -->
  <header class="bg-white shadow-md sticky top-0 z-50">
    <div class="container mx-auto flex justify-between items-center py-4 px-6">
      <h1 class="text-2xl font-bold text-blue-600">Sanjey</h1>
      <nav class="space-x-6">
        <a href="#trading" class="hover:text-blue-600">Trading</a>
        <a href="#chat" class="hover:text-blue-600">AI Chat</a>
        <a href="#clients" class="hover:text-blue-600">Clients</a>
        <a href="#about" class="hover:text-blue-600">About Creator</a>
      </nav>
    </div>
  </header>

  <!-- Hero Section -->
  <section class="bg-gradient-to-r from-blue-600 to-indigo-600 text-white text-center py-20">
    <h2 class="text-4xl font-bold mb-4">Welcome to My Professional Website</h2>
    <p class="text-lg">Trading • OpenAI Chat • Clients • About Me</p>
  </section>

  <!-- Trading Section -->
  <section id="trading" class="container mx-auto py-16 px-6">
    <h3 class="text-3xl font-bold text-center mb-8">📈 Trading Section</h3>
    <div class="grid md:grid-cols-3 gap-6">
      <div class="bg-white shadow-lg p-6 rounded-2xl">
        <h4 class="font-bold">Tata Steel</h4>
        <p>Price: ₹135</p>
      </div>
      <div class="bg-white shadow-lg p-6 rounded-2xl">
        <h4 class="font-bold">Aditya Birla</h4>
        <p>Price: ₹250</p>
      </div>
      <div class="bg-white shadow-lg p-6 rounded-2xl">
        <h4 class="font-bold">Reliance</h4>
        <p>Price: ₹2450</p>
      </div>
    </div>
  </section>

  <!-- AI Chat Section -->
  <section id="chat" class="bg-gray-100 py-16 px-6">
    <h3 class="text-3xl font-bold text-center mb-6">🤖 OpenAI Chat</h3>
    <div class="max-w-2xl mx-auto bg-white shadow-lg rounded-2xl p-6">
      <div id="chat-box" class="h-64 overflow-y-auto border p-4 rounded mb-4"></div>
      <div class="flex">
        <input id="user-input" type="text" placeholder="Type your question..." class="flex-grow border rounded-l px-4 py-2">
        <button onclick="sendMessage()" class="bg-blue-600 text-white px-4 py-2 rounded-r">Send</button>
      </div>
    </div>
  </section>

  <!-- Clients Section -->
  <section id="clients" class="container mx-auto py-16 px-6">
    <h3 class="text-3xl font-bold text-center mb-8">🌟 Our Clients</h3>
    <div class="grid md:grid-cols-3 gap-6 text-center">
      <div class="bg-white shadow-lg p-6 rounded-2xl">Client 1</div>
      <div class="bg-white shadow-lg p-6 rounded-2xl">Client 2</div>
      <div class="bg-white shadow-lg p-6 rounded-2xl">Client 3</div>
    </div>
  </section>

  <!-- About Creator -->
  <section id="about" class="bg-gradient-to-r from-indigo-600 to-purple-600 text-white py-16 px-6">
    <div class="max-w-3xl mx-auto text-center">
      <h3 class="text-3xl font-bold mb-4">👨‍💻 About the Creator</h3>
      <p class="text-lg">This website was proudly created by <strong>D. Sanjey</strong>.  
      I built this site to showcase trading info, AI chat, and client portfolio.</p>
    </div>
  </section>

  <!-- Footer -->
  <footer class="bg-gray-900 text-gray-400 text-center py-6">
    © 2025 | Created by <span class="text-white">D. Sanjey</span>
  </footer>

  <!-- Script for Chat -->
  <script>
    function sendMessage() {
      let input = document.getElementById("user-input");
      let chatBox = document.getElementById("chat-box");

      if (input.value.trim() !== "") {
        let userMessage = `<div class='text-right mb-2'><span class='bg-blue-500 text-white px-3 py-1 rounded-2xl'>${input.value}</span></div>`;
        chatBox.innerHTML += userMessage;

        // Simple AI Reply
        let reply = "Hello! I am your AI assistant. You said: " + input.value;
        let botMessage = `<div class='text-left mb-2'><span class='bg-gray-200 px-3 py-1 rounded-2xl'>${reply}</span></div>`;
        chatBox.innerHTML += botMessage;

        chatBox.scrollTop = chatBox.scrollHeight;
        input.value = "";
      }
    }
  </script>

</body>
</html>
