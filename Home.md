
<html><head></head><body><h1>Genbot - GitHub Wiki</h1>
<h2>🚀 Overview</h2>
<p>Genbot is an AI-powered WhatsApp chatbot that integrates <strong>Google Gemini AI</strong> with <strong>Baileys</strong> to provide intelligent automated responses. It is designed for <strong>fun, automation, and engagement</strong>, running 24/7 on <strong>Raspberry Pi 5</strong> using <strong>Kali Linux</strong>. 😂</p>
<h2>🛠️ Features</h2>
<ul>
<li>✅ <strong>AI-powered responses</strong> using Google Gemini API.</li>
<li>✅ <strong>Handles WhatsApp messages</strong> automatically.</li>
<li>✅ <strong>Detects commands</strong> (e.g., <code inline="">!joke</code>, <code inline="">!quote</code>).</li>
<li>✅ <strong>Provides real-time AI-generated replies.</strong></li>
<li>✅ <strong>Runs 24/7 on Raspberry Pi 5</strong> using PM2.</li>
</ul>
<hr>
<h2>⚙️ Installation Guide</h2>
<h3>1️⃣ <strong>Clone the Repository</strong></h3>
<pre><code class="language-sh"> git clone https://github.com/Mr-BiG1/Genbot.git
 cd Genbot
</code></pre>
<h3>2️⃣ <strong>Install Dependencies</strong></h3>
<pre><code class="language-sh">npm install
</code></pre>
<h3>3️⃣ <strong>Setup Environment Variables</strong></h3>
<p>Create a <code inline="">.env</code> file in the project root and add your API key:</p>
<pre><code>GEMINI_API_KEY=your_google_gemini_api_key_here
</code></pre>
<h3>4️⃣ <strong>Run the Bot</strong></h3>
<pre><code class="language-sh">node bot.js
</code></pre>
<hr>
<h2>🖥️ Deploying on Raspberry Pi 5</h2>
<p>We deployed Genbot on <strong>Kali Linux (ARM)</strong> just for fun! 😂</p>
<h3>1️⃣ <strong>Install PM2 for process management</strong></h3>
<pre><code class="language-sh">npm install -g pm2
</code></pre>
<h3>2️⃣ <strong>Start the bot using PM2</strong></h3>
<pre><code class="language-sh">pm2 start bot.js --name GenBot
</code></pre>
<h3>3️⃣ <strong>Auto-restart on boot</strong></h3>
<pre><code class="language-sh">pm2 startup
pm2 save
</code></pre>
<hr>
<h2>📜 Commands</h2>
<p>Genbot responds to the following commands:</p>

Command | Functionality
-- | --
!joke | Sends a joke 😂
!quote | Sends an inspirational quote 🌟
!ai <message> | Uses Gemini AI to respond intelligently 🤖
!help | Lists available commands 📜


<hr>
<h2>🔐 Preventing WhatsApp Ban</h2>
<p>To <strong>reduce the risk of getting banned</strong>, follow these best practices:</p>
<ul>
<li>✅ <strong>Use a WhatsApp Business Account.</strong></li>
<li>✅ <strong>Avoid spamming &amp; mass messaging.</strong></li>
<li>✅ <strong>Limit automated replies to human-like interactions.</strong></li>
<li>✅ <strong>Respect WhatsApp’s policies.</strong></li>
</ul>
<hr>
<h2>🤔 Why Use This Bot?</h2>
<p>✅ Automate WhatsApp responses.
✅ Engage users with AI-powered conversations.
✅ Fun project for experimenting with AI and automation.</p>
<hr>
<h2>🤝 Contributing</h2>
<p>Want to improve <strong>Genbot</strong>? Feel free to <strong>fork</strong> the repo, submit <strong>pull requests</strong>, or <strong>open issues</strong>!</p>
<hr>
<h2>📜 License</h2>
<p>This project is licensed under the <strong>MIT License</strong>.</p>
<hr>
<h2>🙏 Acknowledgments</h2>
<ul>
<li><strong>Google Gemini AI</strong> – for providing AI responses.</li>
<li><strong>Baileys</strong> – for handling WhatsApp automation.</li>
<li><strong>Kali Linux on Raspberry Pi 5</strong> – just for fun! 😂</li>
</ul>
<p>📩 Feel free to reach out if you have any questions or feedback!</p></body></html>