<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <meta name="theme-color" content="#0a0e17" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <title>Max</title>
  <style>
    :root {
      --bg: #0a0e17; --card: #111827; --input: #1a2332; --accent: #00d4ff;
      --text: #e8f0fe; --text-dim: #8b9cb3; --border: #1e293b; --danger: #ef4444;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }
    html, body { height: 100%; height: 100dvh; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; background: var(--bg); color: var(--text); overflow: hidden; }
    .screen { display: none; height: 100%; height: 100dvh; flex-direction: column; }
    .screen.active { display: flex; }

    #standby { justify-content: center; align-items: center; background: radial-gradient(ellipse at center, #0f172a 0%, #0a0e17 70%); text-align: center; padding: 24px; }
    .logo { width: 100px; height: 100px; border: 2px solid var(--accent); border-radius: 50%; display: flex; align-items: center; justify-content: center; margin: 0 auto 20px; box-shadow: 0 0 35px rgba(0,212,255,0.3); animation: pulse 3s ease-in-out infinite; }
    .logo span { font-size: 40px; font-weight: 700; color: var(--accent); }
    @keyframes pulse { 0%,100%{box-shadow:0 0 25px rgba(0,212,255,0.25)} 50%{box-shadow:0 0 50px rgba(0,212,255,0.5)} }
    h1 { font-size: 28px; letter-spacing: 6px; margin-bottom: 6px; }
    .subtitle { color: var(--text-dim); font-size: 14px; margin-bottom: 30px; }
    .wake-text { color: var(--text-dim); font-size: 13px; margin-bottom: 8px; }
    .phrase { color: var(--accent); font-size: 15px; margin-bottom: 24px; }
    .input-row { display: flex; gap: 8px; width: 100%; max-width: 320px; margin: 0 auto 20px; }
    .input-row input { flex: 1; background: var(--input); border: 1px solid var(--border); border-radius: 12px; padding: 12px 14px; color: var(--text); font-size: 15px; outline: none; }
    .input-row input:focus { border-color: var(--accent); }
    .input-row button { background: var(--accent); color: #000; border: none; border-radius: 12px; padding: 0 18px; font-weight: 600; font-size: 14px; }
    .mic-btn { width: 52px; height: 52px; border-radius: 50%; background: var(--card); border: 1px solid var(--border); display: flex; align-items: center; justify-content: center; margin: 0 auto; }
    .mic-btn svg { width: 22px; height: 22px; fill: var(--text); }

    #main { background: var(--bg); }
    .header { display: flex; justify-content: space-between; align-items: center; padding: 14px 16px; padding-top: max(14px, env(safe-area-inset-top)); border-bottom: 1px solid var(--border); background: rgba(10,14,23,0.95); }
    .header-left { display: flex; align-items: center; gap: 10px; }
    .dot { width: 8px; height: 8px; background: #22c55e; border-radius: 50%; box-shadow: 0 0 8px #22c55e; }
    .header-title { font-weight: 600; letter-spacing: 2px; font-size: 16px; }
    .header-right button { background: transparent; border: 1px solid var(--border); color: var(--text); width: 34px; height: 34px; border-radius: 8px; font-size: 13px; margin-left: 6px; }

    .chat-area { flex: 1; padding: 16px; overflow-y: auto; display: flex; flex-direction: column; gap: 12px; }
    .message { max-width: 85%; padding: 12px 15px; border-radius: 16px; font-size: 15px; line-height: 1.45; animation: fadeIn 0.25s ease; }
    @keyframes fadeIn { from{opacity:0;transform:translateY(6px)} to{opacity:1;transform:translateY(0)} }
    .message.bot { align-self: flex-start; background: var(--card); border: 1px solid var(--border); }
    .message.user { align-self: flex-end; background: var(--accent); color: #000; font-weight: 500; }

    .input-bar { display: flex; align-items: center; gap: 8px; padding: 10px 12px; padding-bottom: max(10px, env(safe-area-inset-bottom)); border-top: 1px solid var(--border); background: rgba(10,14,23,0.98); }
    .input-bar .mic-btn { width: 44px; height: 44px; margin: 0; }
    .input-bar input { flex: 1; background: var(--input); border: 1px solid var(--border); border-radius: 22px; padding: 11px 16px; color: var(--text); font-size: 15px; outline: none; }
    .send-btn { width: 44px; height: 44px; border-radius: 50%; background: var(--accent); border: none; color: #000; font-size: 18px; font-weight: 700; }

    .side-panel { position: fixed; top: 0; right: -100%; width: min(340px, 90vw); height: 100%; height: 100dvh; background: var(--card); z-index: 100; transition: right 0.3s ease; display: flex; flex-direction: column; border-left: 1px solid var(--border); }
    .side-panel.open { right: 0; }
    .panel-header { display: flex; justify-content: space-between; align-items: center; padding: 16px; padding-top: max(16px, env(safe-area-inset-top)); border-bottom: 1px solid var(--border); }
    .panel-header h2 { font-size: 17px; }
    .close-btn { background: none; border: none; color: var(--text-dim); font-size: 20px; }
    .panel-body { flex: 1; overflow-y: auto; padding: 16px; }

    .add-task-row { display: flex; gap: 8px; margin-bottom: 16px; }
    .add-task-row input { flex: 1; background: var(--input); border: 1px solid var(--border); border-radius: 10px; padding: 10px 12px; color: var(--text); font-size: 14px; outline: none; }
    .add-task-row button { width: 42px; background: var(--accent); border: none; border-radius: 10px; color: #000; font-size: 20px; font-weight: 700; }
    .task-list { list-style: none; display: flex; flex-direction: column; gap: 8px; }
    .task-item { display: flex; align-items: center; gap: 10px; background: var(--input); padding: 12px; border-radius: 12px; border: 1px solid var(--border); }
    .task-item input[type="checkbox"] { width: 18px; height: 18px; accent-color: var(--accent); }
    .task-item span { flex: 1; font-size: 14px; }
    .task-item.done span { text-decoration: line-through; color: var(--text-dim); }
    .task-item .delete-btn { background: none; border: none; color: var(--text-dim); font-size: 16px; padding: 4px; }

    .setting-group { margin-bottom: 20px; }
    .setting-group label { display: block; font-size: 13px; color: var(--text-dim); margin-bottom: 6px; }
    .setting-group input { width: 100%; background: var(--input); border: 1px solid var(--border); border-radius: 10px; padding: 11px 14px; color: var(--text); font-size: 14px; outline: none; margin-bottom: 8px; }
    .action-btn { width: 100%; padding: 12px; background: var(--input); border: 1px solid var(--border); border-radius: 12px; color: var(--text); font-size: 14px; cursor: pointer; }
    .action-btn.primary { background: var(--accent); color: #000; font-weight: 600; border: none; }

    .overlay { position: fixed; inset: 0; background: rgba(0,0,0,0.5); z-index: 90; opacity: 0; pointer-events: none; transition: opacity 0.3s; }
    .overlay.visible { opacity: 1; pointer-events: auto; }
  </style>
</head>
<body>

  <div id="standby" class="screen active">
    <div class="logo"><span>M</span></div>
    <h1>MAX</h1>
    <p class="subtitle">Personal AI Assistant</p>
    <p class="wake-text">Say or type the wake phrase</p>
    <p class="phrase">“wake up daddy's home”</p>
    <div class="input-row">
      <input type="text" id="wakeInput" placeholder="Type wake phrase..." autocomplete="off" />
      <button onclick="tryWake()">Wake</button>
    </div>
    <button class="mic-btn"><svg viewBox="0 0 24 24"><path d="M12 14c1.66 0 3-1.34 3-3V5c0-1.66-1.34-3-3-3S9 3.34 9 5v6c0 1.66 1.34 3 3 3zm-1-9c0-.55.45-1 1-1s1 .45 1 1v6c0 .55-.45 1-1 1s-1-.45-1-1V5zm6 6c0 2.76-2.24 5-5 5s-5-2.24-5-5H5c0 3.53 2.61 6.43 6 6.92V21h2v-3.08c3.39-.49 6-3.39 6-6.92h-2z"/></svg></button>
  </div>

  <div id="main" class="screen">
    <div class="header">
      <div class="header-left"><div class="dot"></div><div class="header-title">MAX</div></div>
      <div class="header-right">
        <button onclick="toggleLanguage()">EN</button>
        <button onclick="openTasks()">☰</button>
        <button onclick="openSettings()">⚙</button>
      </div>
    </div>
    <div class="chat-area" id="chatArea"></div>
    <div class="input-bar">
      <button class="mic-btn"><svg viewBox="0 0 24 24"><path d="M12 14c1.66 0 3-1.34 3-3V5c0-1.66-1.34-3-3-3S9 3.34 9 5v6c0 1.66 1.34 3 3 3zm-1-9c0-.55.45-1 1-1s1 .45 1 1v6c0 .55-.45 1-1 1s-1-.45-1-1V5zm6 6c0 2.76-2.24 5-5 5s-5-2.24-5-5H5c0 3.53 2.61 6.43 6 6.92V21h2v-3.08c3.39-.49 6-3.39 6-6.92h-2z"/></svg></button>
      <input type="text" id="userInput" placeholder="Talk to Max..." autocomplete="off" />
      <button class="send-btn" onclick="sendMessage()">➤</button>
    </div>
  </div>

  <div id="tasksPanel" class="side-panel">
    <div class="panel-header"><h2>Tasks</h2><button class="close-btn" onclick="closePanels()">✕</button></div>
    <div class="panel-body">
      <div class="add-task-row">
        <input type="text" id="newTaskInput" placeholder="New task..." />
        <button onclick="addTask()">+</button>
      </div>
      <ul class="task-list" id="taskList"></ul>
    </div>
  </div>

  <div id="settingsPanel" class="side-panel">
    <div class="panel-header"><h2>Settings</h2><button class="close-btn" onclick="closePanels()">✕</button></div>
    <div class="panel-body">
      <div class="setting-group">
        <label>Groq API Key (free)</label>
        <input type="password" id="apiKeyInput" placeholder="Paste your gsk_ key here" />
        <button class="action-btn primary" onclick="saveApiKey()">Save Key</button>
        <p style="font-size:12px;color:var(--text-dim);margin-top:8px;">Get free key at console.groq.com</p>
      </div>
      <div class="setting-group">
        <label>Your Name</label>
        <input type="text" id="nameInput" placeholder="Boss" />
        <button class="action-btn" onclick="saveName()">Save Name</button>
      </div>
    </div>
  </div>

  <div id="overlay" class="overlay" onclick="closePanels()"></div>

  <script>
    let userName = localStorage.getItem('max_user_name') || "Boss";
    let tasks = JSON.parse(localStorage.getItem('max_tasks') || "[]");
    let apiKey = localStorage.getItem('max_api_key') || "";

    const wakeInput = document.getElementById('wakeInput');
    const userInput = document.getElementById('userInput');
    const chatArea = document.getElementById('chatArea');
    const taskList = document.getElementById('taskList');
    const newTaskInput = document.getElementById('newTaskInput');

    document.getElementById('apiKeyInput').value = apiKey;
    document.getElementById('nameInput').value = userName === "Boss" ? "" : userName;

    wakeInput.addEventListener('keydown', e => { if (e.key === 'Enter') tryWake(); });
    userInput.addEventListener('keydown', e => { if (e.key === 'Enter') sendMessage(); });
    newTaskInput.addEventListener('keydown', e => { if (e.key === 'Enter') addTask(); });

    if (window.speechSynthesis) {
      window.speechSynthesis.onvoiceschanged = () => window.speechSynthesis.getVoices();
      window.speechSynthesis.getVoices();
    }

    function tryWake() {
      const text = wakeInput.value.trim().toLowerCase();
      if (text.includes("wake up") || text.includes("daddy's home") || text === "max") {
        document.getElementById('standby').classList.remove('active');
        document.getElementById('main').classList.add('active');

        let greeting = `Hi ${userName}, welcome. Systems online.`;
        const pending = tasks.filter(t => !t.done);

        if (pending.length > 0) {
          const taskWord = pending.length === 1 ? "task" : "tasks";
          greeting += ` You have ${pending.length} pending ${taskWord}.`;
        } else {
          greeting += ` What are you planning to do today?`;
        }

        addBotMessage(greeting);
        speak(greeting);
      } else {
        wakeInput.value = '';
        wakeInput.placeholder = "Say: wake up daddy's home";
      }
    }

    function addBotMessage(text) {
      const div = document.createElement('div');
      div.className = 'message bot';
      div.textContent = text;
      chatArea.appendChild(div);
      chatArea.scrollTop = chatArea.scrollHeight;
    }

    function addUserMessage(text) {
      const div = document.createElement('div');
      div.className = 'message user';
      div.textContent = text;
      chatArea.appendChild(div);
      chatArea.scrollTop = chatArea.scrollHeight;
    }

    async function sendMessage() {
      const text = userInput.value.trim();
      if (!text) return;
      addUserMessage(text);
      userInput.value = '';

      const nameMatch = text.match(/(?:my name is|mera naam(?: hai)?|i am|i'm)\s+([a-zA-Z]+)/i);
      if (nameMatch) {
        userName = nameMatch[1].charAt(0).toUpperCase() + nameMatch[1].slice(1);
        localStorage.setItem('max_user_name', userName);
      }

      const localReply = getLocalReply(text);
      if (localReply) {
        setTimeout(() => {
          addBotMessage(localReply);
          speak(localReply);
        }, 400);
        return;
      }

      addBotMessage("Thinking...");
      try {
        const aiReply = await callAI(text);
        chatArea.removeChild(chatArea.lastChild);
        addBotMessage(aiReply);
        speak(aiReply);
      } catch (err) {
        chatArea.removeChild(chatArea.lastChild);
        const fallback = apiKey ? "Sorry Boss, I couldn't connect to the AI right now." : "Please add your free Groq API key in Settings so I can answer properly, Boss.";
        addBotMessage(fallback);
        speak(fallback);
      }
    }

    function getLocalReply(text) {
      const t = text.toLowerCase();
      if (t.match(/(?:my name is|mera naam|i am|i'm)\s+[a-zA-Z]+/i)) return `Got it. I'll call you ${userName} from now on.`;
      if (t.includes("hello") || t.includes("hi") || t.includes("hey")) return `Hello ${userName}. How can I help you?`;
      if (t.includes("how are you")) return `All systems running perfectly, ${userName}.`;
      if (t.includes("your name") || t.includes("who are you")) return `I am Max, your personal AI assistant.`;
      if (t.includes("what is my name") || t.includes("do you know my name")) return `Your name is ${userName}.`;
      if (t.includes("task") || t.includes("todo") || t.includes("pending")) {
        const pending = tasks.filter(task => !task.done);
        if (pending.length === 0) return `You have no pending tasks, ${userName}.`;
        const taskNames = pending.map(task => task.text).join(", ");
        const taskWord = pending.length === 1 ? "task" : "tasks";
        return `You have ${pending.length} pending ${taskWord}: ${taskNames}.`;
      }
      if (t.includes("thank")) return `You're welcome, ${userName}.`;
      if (t.includes("bye") || t.includes("goodbye")) return `Goodbye ${userName}.`;
      if (t.includes("time")) return `Current time is ${new Date().toLocaleTimeString()}, ${userName}.`;
      if (t.includes("date")) return `Today is ${new Date().toLocaleDateString()}, ${userName}.`;
      return null;
    }

    async function callAI(userText) {
      if (!apiKey) throw new Error("No API key");

      const systemPrompt = `You are Max, a loyal personal AI assistant inspired by Jarvis. You call the user "${userName}" or "Boss". Be helpful, concise, slightly witty, and polite. Keep answers clear and useful.`;

      const response = await fetch("https://api.groq.com/openai/v1/chat/completions", {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
          "Authorization": `Bearer ${apiKey}`
        },
        body: JSON.stringify({
          model: "llama-3.3-70b-versatile",
          messages: [
            { role: "system", content: systemPrompt },
            { role: "user", content: userText }
          ],
          temperature: 0.7,
          max_tokens: 800
        })
      });

      if (!response.ok) throw new Error("API error");
      const data = await response.json();
      return data.choices[0].message.content.trim();
    }

    function speak(text) {
      if (!window.speechSynthesis) return;
      window.speechSynthesis.cancel();
      const utterance = new SpeechSynthesisUtterance(text);
      utterance.rate = 0.95;
      utterance.pitch = 0.82;
      utterance.volume = 1.0;
      utterance.lang = 'en-US';
      const voices = window.speechSynthesis.getVoices();
      let selectedVoice = voices.find(v => v.name.toLowerCase().includes('male') || v.name.toLowerCase().includes('david') || v.name.toLowerCase().includes('mark') || v.name.toLowerCase().includes('google uk english male'));
      if (!selectedVoice) selectedVoice = voices.find(v => v.lang.startsWith('en'));
      if (selectedVoice) utterance.voice = selectedVoice;
      window.speechSynthesis.speak(utterance);
    }

    function openTasks() { renderTasks(); document.getElementById('tasksPanel').classList.add('open'); document.getElementById('overlay').classList.add('visible'); }
    function openSettings() { document.getElementById('settingsPanel').classList.add('open'); document.getElementById('overlay').classList.add('visible'); }
    function closePanels() {
      document.getElementById('tasksPanel').classList.remove('open');
      document.getElementById('settingsPanel').classList.remove('open');
      document.getElementById('overlay').classList.remove('visible');
    }

    function saveApiKey() {
      apiKey = document.getElementById('apiKeyInput').value.trim();
      localStorage.setItem('max_api_key', apiKey);
      alert(apiKey ? "API Key saved!" : "API Key cleared");
    }

    function saveName() {
      const name = document.getElementById('nameInput').value.trim();
      if (name) {
        userName = name;
        localStorage.setItem('max_user_name', userName);
        alert("Name saved!");
      }
    }

    function addTask() {
      const text = newTaskInput.value.trim();
      if (!text) return;
      tasks.unshift({ id: Date.now(), text, done: false });
      localStorage.setItem('max_tasks', JSON.stringify(tasks));
      newTaskInput.value = '';
      renderTasks();
    }

    function toggleTask(id) {
      const task = tasks.find(t => t.id === id);
      if (task) { task.done = !task.done; localStorage.setItem('max_tasks', JSON.stringify(tasks)); renderTasks(); }
    }

    function deleteTask(id) {
      tasks = tasks.filter(t => t.id !== id);
      localStorage.setItem('max_tasks', JSON.stringify(tasks));
      renderTasks();
    }

    function renderTasks() {
      taskList.innerHTML = '';
      if (tasks.length === 0) {
        taskList.innerHTML = '<li style="color:var(--text-dim);text-align:center;padding:20px;font-size:14px;">No tasks yet</li>';
        return;
      }
      tasks.forEach(task => {
        const li = document.createElement('li');
        li.className = 'task-item' + (task.done ? ' done' : '');
        li.innerHTML = `<input type="checkbox" \( {task.done ? 'checked' : ''} onchange="toggleTask( \){task.id})" /><span>\( {task.text}</span><button class="delete-btn" onclick="deleteTask( \){task.id})">✕</button>`;
        taskList.appendChild(li);
      });
    }

    function toggleLanguage() {}
  </script>
</body>
</html>
