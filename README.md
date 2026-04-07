# nabishadin2015-lab-works-23
this is my second git reporsitry
// ============================================================
//  ChatGPT Clone — script.js
//  Static UI with simulated responses for demo purposes.
// ============================================================

// ---- DOM REFS ----
const sidebar      = document.getElementById('sidebar');
const main         = document.getElementById('main');
const closeSidebar = document.getElementById('closeSidebar');
const openSidebar  = document.getElementById('openSidebar');
const newChatBtn   = document.getElementById('newChatBtn');
const chatWindow   = document.getElementById('chatWindow');
const welcomeState = document.getElementById('welcomeState');
const messagesEl   = document.getElementById('messages');
const userInput    = document.getElementById('userInput');
const sendBtn      = document.getElementById('sendBtn');
const historyList  = document.getElementById('historyList');

// ---- STATE ----
let chatSessions   = [];   // array of {id, title, messages[]}
let activeChatId   = null;
let isTyping       = false;

// Static demo responses
const demoResponses = [
  "That's a great question! I can help you with that. Here's a detailed explanation to get you started.",
  "Sure! Let me break that down for you step by step so it's easy to understand.",
  "Interesting topic! Here's what you need to know about it.",
  "Great, I can definitely assist with that. Let me put together a helpful response for you.",
  "Here's a concise answer: the key idea is to keep things simple and build from there.",
  "I'd love to help! Let me walk you through the basics and we can dive deeper if needed.",
  "Of course! This is a common question and I'll explain it in simple terms.",
];

// ============================================================
//  SIDEBAR TOGGLE
// ============================================================
closeSidebar.addEventListener('click', () => {
  sidebar.classList.add('hidden');
  openSidebar.style.display = 'flex';
  addOverlay();
});

openSidebar.addEventListener('click', () => {
  sidebar.classList.remove('hidden');
  openSidebar.style.display = 'none';
  removeOverlay();
});

function addOverlay() {
  if (window.innerWidth > 768) return;
  let ov = document.querySelector('.overlay');
  if (!ov) {
    ov = document.createElement('div');
    ov.className = 'overlay';
    document.body.appendChild(ov);
    ov.addEventListener('click', () => {
      sidebar.classList.add('hidden');
      openSidebar.style.display = 'flex';
      ov.classList.remove('active');
    });
  }
  ov.classList.add('active');
}

function removeOverlay() {
  const ov = document.querySelector('.overlay');
  if (ov) ov.classList.remove('active');
}

// On mobile, start with sidebar hidden
if (window.innerWidth <= 768) {
  sidebar.classList.add('hidden');
  openSidebar.style.display = 'flex';
}

// ============================================================
//  NEW CHAT
// ============================================================
newChatBtn.addEventListener('click', startNewChat);

function startNewChat() {
  // Save current chat if it has messages
  if (activeChatId !== null) {
    const session = chatSessions.find(s => s.id === activeChatId);
    if (session && session.messages.length === 0) return; // already empty
  }

  // Create new session
  const id = Date.now();
  chatSessions.push({ id, title: 'New chat', messages: [] });
  activeChatId = id;

  // Clear UI
  messagesEl.innerHTML = '';
  welcomeState.style.display = 'flex';
  userInput.value = '';
  userInput.style.height = 'auto';
  updateSendBtn();

  // Close sidebar on mobile
  if (window.innerWidth <= 768) {
    sidebar.classList.add('hidden');
    openSidebar.style.display = 'flex';
    removeOverlay();
  }

  renderHistory();
}

// ============================================================
//  HISTORY RENDERING
// ============================================================
function renderHistory() {
  historyList.innerHTML = '';
  [...chatSessions].reverse().forEach(session => {
    const item = document.createElement('div');
    item.className = 'history-item' + (session.id === activeChatId ? ' active' : '');
    item.innerHTML = `
      <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
        <path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/>
      </svg>
      <span>${escapeHtml(session.title)}</span>`;
    item.addEventListener('click', () => loadChat(session.id));
    historyList.appendChild(item);
  });
}

function loadChat(id) {
  activeChatId = id;
  const session = chatSessions.find(s => s.id === id);
  if (!session) return;

  messagesEl.innerHTML = '';
  if (session.messages.length > 0) {
    welcomeState.style.display = 'none';
    session.messages.forEach(msg => renderMessage(msg.role, msg.content, false));
  } else {
    welcomeState.style.display = 'flex';
  }

  renderHistory();
  chatWindow.scrollTop = chatWindow.scrollHeight;

  if (window.innerWidth <= 768) {
    sidebar.classList.add('hidden');
    openSidebar.style.display = 'flex';
    removeOverlay();
  }
}

// ============================================================
//  SEND MESSAGE
// ============================================================
function sendMessage() {
  const text = userInput.value.trim();
  if (!text || isTyping) return;

  // Ensure there's an active chat
  if (activeChatId === null) {
    const id = Date.now();
    chatSessions.push({ id, title: text.slice(0, 30), messages: [] });
    activeChatId = id;
  }

  const session = chatSessions.find(s => s.id === activeChatId);

  // Update title from first message
  if (session.messages.length === 0) {
    session.title = text.length > 28 ? text.slice(0, 28) + '…' : text;
  }

  // Hide welcome state
  welcomeState.style.display = 'none';

  // Add user message
  session.messages.push({ role: 'user', content: text });
  renderMessage('user', text);

  userInput.value = '';
  userInput.style.height = 'auto';
  updateSendBtn();

  // Simulate assistant response
  simulateResponse(session);
  renderHistory();
}

function simulateResponse(session) {
  isTyping = true;
  updateSendBtn();

  // Show typing indicator
  const typingEl = document.createElement('div');
  typingEl.className = 'message assistant';
  typingEl.innerHTML = `
    <div class="msg-header">
      <div class="msg-avatar">
        <svg width="16" height="16" viewBox="0 0 41 41" fill="none">
          <path d="M37.532 16.87a9.963 9.963 0 0 0-.856-8.184 10.078 10.078 0 0 0-10.855-4.835A9.964 9.964 0 0 0 18.306.5a10.079 10.079 0 0 0-9.614 6.977 9.967 9.967 0 0 0-6.664 4.834 10.08 10.08 0 0 0 1.24 11.817 9.965 9.965 0 0 0 .856 8.185 10.079 10.079 0 0 0 10.855 4.835 9.965 9.965 0 0 0 7.516 3.35 10.078 10.078 0 0 0 9.617-6.981 9.967 9.967 0 0 0 6.663-4.834 10.079 10.079 0 0 0-1.243-11.813z" fill="currentColor"/>
        </svg>
      </div>
      <span class="msg-name">ChatGPT</span>
    </div>
    <div class="typing-indicator">
      <span></span><span></span><span></span>
    </div>`;
  messagesEl.appendChild(typingEl);
  chatWindow.scrollTop = chatWindow.scrollHeight;

  const delay = 1000 + Math.random() * 800;
  setTimeout(() => {
    typingEl.remove();

    const response = demoResponses[Math.floor(Math.random() * demoResponses.length)];
    session.messages.push({ role: 'assistant', content: response });
    renderMessage('assistant', response);

    isTyping = false;
    updateSendBtn();
    chatWindow.scrollTop = chatWindow.scrollHeight;
  }, delay);
}

// ============================================================
//  RENDER A SINGLE MESSAGE
// ============================================================
function renderMessage(role, content, animate = true) {
  const msgEl = document.createElement('div');
  msgEl.className = `message ${role}`;
  if (!animate) msgEl.style.animation = 'none';

  if (role === 'user') {
    msgEl.innerHTML = `<div class="bubble">${escapeHtml(content)}</div>`;
  } else {
    msgEl.innerHTML = `
      <div class="msg-header">
        <div class="msg-avatar">
          <svg width="16" height="16" viewBox="0 0 41 41" fill="none">
            <path d="M37.532 16.87a9.963 9.963 0 0 0-.856-8.184 10.078 10.078 0 0 0-10.855-4.835A9.964 9.964 0 0 0 18.306.5a10.079 10.079 0 0 0-9.614 6.977 9.967 9.967 0 0 0-6.664 4.834 10.08 10.08 0 0 0 1.24 11.817 9.965 9.965 0 0 0 .856 8.185 10.079 10.079 0 0 0 10.855 4.835 9.965 9.965 0 0 0 7.516 3.35 10.078 10.078 0 0 0 9.617-6.981 9.967 9.967 0 0 0 6.663-4.834 10.079 10.079 0 0 0-1.243-11.813z" fill="currentColor"/>
          </svg>
        </div>
        <span class="msg-name">ChatGPT</span>
      </div>
      <div class="bubble">${escapeHtml(content)}</div>`;
  }

  messagesEl.appendChild(msgEl);
  chatWindow.scrollTop = chatWindow.scrollHeight;
}

// ============================================================
//  SUGGESTION CARD FILL
// ============================================================
function fillInput(card) {
  const sub = card.querySelector('.suggestion-sub').textContent;
  userInput.value = sub;
  userInput.focus();
  autoResize(userInput);
  updateSendBtn();
}

// ============================================================
//  INPUT HELPERS
// ============================================================
function autoResize(el) {
  el.style.height = 'auto';
  el.style.height = Math.min(el.scrollHeight, 200) + 'px';
  updateSendBtn();
}

function handleKey(e) {
  if (e.key === 'Enter' && !e.shiftKey) {
    e.preventDefault();
    sendMessage();
  }
}

function updateSendBtn() {
  const hasText = userInput.value.trim().length > 0;
  if (hasText && !isTyping) {
    sendBtn.classList.add('active');
  } else {
    sendBtn.classList.remove('active');
  }
}

userInput.addEventListener('input', updateSendBtn);

// ============================================================
//  UTILS
// ============================================================
function escapeHtml(str) {
  return str
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;')
    .replace(/'/g, '&#039;');
}

// ============================================================
//  INIT — seed a default chat
// ============================================================
(function init() {
  const id = Date.now();
  chatSessions.push({ id, title: 'New chat', messages: [] });
  activeChatId = id;
  renderHistory();
})();
