<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Olivier King Raphael - Portfolio</title>
    <style>
        /* General reset and body styles */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            font-family: 'Courier New', monospace;
            background-color: #121212;
            color: #00FF41;
            line-height: 1.6;
            padding: 0;
            overflow-x: hidden;
        }
        a {
            text-decoration: none;
            color: inherit;
        }

        /* Header */
        header {
            padding: 60px 20px;
            text-align: center;
            background: #1a1a1a;
            border-bottom: 2px solid #00FF41;
        }
        header h1 {
            font-size: 4rem;
            font-weight: bold;
            color: #00FF41;
        }
        header p {
            font-size: 1.5rem;
            color: #666;
        }

        /* Portfolio Section */
        .portfolio {
            padding: 40px;
            max-width: 900px;
            margin: 30px auto;
            background-color: #1a1a1a;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.5);
        }
        .portfolio h2 {
            font-size: 2.5rem;
            color: #00FF41;
            margin-bottom: 20px;
        }
        .portfolio p {
            font-size: 1.1rem;
            color: #ccc;
            line-height: 1.8;
        }
        .portfolio .contact-info {
            margin-top: 30px;
            color: #00FF41;
        }

        /* Chat Interface */
        .chat-container {
            position: fixed;
            bottom: 20px;
            right: 20px;
            width: 300px;
            height: 400px;
            background: #1a1a1a;
            border: 2px solid #00FF41;
            border-radius: 10px;
            display: flex;
            flex-direction: column;
        }
        .chat-header {
            padding: 10px;
            background: #00FF41;
            color: #121212;
            text-align: center;
            font-size: 1.2rem;
            border-top-left-radius: 10px;
            border-top-right-radius: 10px;
        }
        .chat-box {
            flex-grow: 1;
            overflow-y: auto;
            padding: 10px;
            color: #00FF41;
            font-size: 1rem;
            background: #121212;
        }
        .chat-input {
            padding: 10px;
            border-top: 2px solid #00FF41;
            background: #1a1a1a;
            color: #00FF41;
            border: none;
            outline: none;
            font-size: 1rem;
        }
        .chat-input:focus {
            border: 2px solid #00FF41;
        }

        footer {
            text-align: center;
            padding: 20px;
            background-color: #121212;
            color: #00FF41;
            font-size: 1rem;
            border-top: 2px solid #00FF41;
        }

    </style>
</head>
<body>

    <!-- Header Section -->
    <header>
        <h1>Olivier King Raphael</h1>
        <p>Cyber Security Enthusiast | Developer | Hacker</p>
    </header>

    <!-- Portfolio Section -->
    <section class="portfolio">
        <h2>About Me</h2>
        <p>Hello, I am Olivier King Raphael, a passionate cybersecurity expert and web developer. With a deep understanding of hacking techniques, ethical hacking, and coding, I create secure digital environments and solve complex problems through technology.</p>
        
        <h2>Contact</h2>
        <p class="contact-info">Email: <a href="mailto:kingbullet588@gmail.com">kingbullet588@gmail.com</a></p>
    </section>

    <!-- Chat Interface -->
    <div class="chat-container">
        <div class="chat-header">
            Chat with Me
        </div>
        <div class="chat-box" id="chat-box">
            <!-- Chat messages will appear here -->
        </div>
        <input type="text" id="chat-input" class="chat-input" placeholder="Type a message..." onkeydown="sendMessage(event)">
    </div>

    <!-- Footer -->
    <footer>
        <p>© 2025 Olivier King Raphael | Cyber Security Enthusiast</p>
    </footer>

    <script>
        function sendMessage(event) {
            if (event.key === 'Enter') {
                const inputField = document.getElementById('chat-input');
                const chatBox = document.getElementById('chat-box');
                const message = inputField.value.trim();

                if (message !== "") {
                    const messageDiv = document.createElement('div');
                    messageDiv.textContent = `You: ${message}`;
                    messageDiv.style.marginBottom = '10px';
                    chatBox.appendChild(messageDiv);
                    inputField.value = "";
                    chatBox.scrollTop = chatBox.scrollHeight;
                }
            }
        }
    </script>

</body>
</html>