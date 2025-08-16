<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Interactive Website Button</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        
        .main-container {
            text-align: center;
            padding: 2rem;
        }
        
        .open-website-btn {
            background: linear-gradient(45deg, #ff6b6b, #ee5a6f);
            color: white;
            border: none;
            padding: 20px 40px;
            font-size: 1.2rem;
            font-weight: bold;
            border-radius: 50px;
            cursor: pointer;
            box-shadow: 0 10px 30px rgba(255, 107, 107, 0.4);
            transition: all 0.3s ease;
            text-transform: uppercase;
            letter-spacing: 1px;
        }
        
        .open-website-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 40px rgba(255, 107, 107, 0.6);
            background: linear-gradient(45deg, #ee5a6f, #ff6b6b);
        }
        
        .open-website-btn:active {
            transform: translateY(-1px);
        }
        
        /* New Website Styles */
        .new-website {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: white;
            z-index: 1000;
            overflow-y: auto;
        }
        
        .navbar {
            background: linear-gradient(90deg, #2c3e50, #34495e);
            color: white;
            padding: 0;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            position: sticky;
            top: 0;
            z-index: 100;
        }
        
        .nav-container {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 2rem;
        }
        
        .logo {
            font-size: 1.8rem;
            font-weight: bold;
            color: #3498db;
            text-decoration: none;
            padding: 1rem 0;
        }
        
        .nav-menu {
            display: flex;
            list-style: none;
            gap: 0;
        }
        
        .nav-item {
            position: relative;
        }
        
        .nav-link {
            color: white;
            text-decoration: none;
            padding: 1.5rem 1.5rem;
            display: block;
            transition: all 0.3s ease;
            border-radius: 0;
        }
        
        .nav-link:hover {
            background: rgba(52, 152, 219, 0.2);
            color: #3498db;
        }
        
        .close-btn {
            background: #e74c3c;
            color: white;
            border: none;
            padding: 0.5rem 1rem;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1rem;
            transition: background 0.3s ease;
        }
        
        .close-btn:hover {
            background: #c0392b;
        }
        
        .content {
            padding: 3rem 2rem;
            max-width: 1200px;
            margin: 0 auto;
        }
        
        .hero {
            text-align: center;
            margin-bottom: 3rem;
        }
        
        .hero h1 {
            font-size: 3rem;
            color: #2c3e50;
            margin-bottom: 1rem;
            background: linear-gradient(45deg, #3498db, #9b59b6);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }
        
        .hero p {
            font-size: 1.2rem;
            color: #7f8c8d;
            max-width: 600px;
            margin: 0 auto;
        }
        
        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }
        
        .feature-card {
            background: white;
            padding: 2rem;
            border-radius: 15px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }
        
        .feature-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(0,0,0,0.15);
        }
        
        .feature-icon {
            width: 60px;
            height: 60px;
            background: linear-gradient(45deg, #3498db, #9b59b6);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 1.5rem;
            margin-bottom: 1rem;
        }
        
        .feature-card h3 {
            color: #2c3e50;
            margin-bottom: 1rem;
            font-size: 1.3rem;
        }
        
        .feature-card p {
            color: #7f8c8d;
            line-height: 1.6;
        }
        
        /* Tutorial Styles */
        .tutorial-section {
            margin: 4rem 0;
        }
        
        .section-intro {
            font-size: 1.1rem;
            color: #7f8c8d;
            text-align: center;
            margin-bottom: 3rem;
            max-width: 800px;
            margin-left: auto;
            margin-right: auto;
        }
        
        .tutorial-steps {
            display: flex;
            flex-direction: column;
            gap: 2rem;
        }
        
        .step-card {
            display: flex;
            background: white;
            border-radius: 15px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            overflow: hidden;
            transition: transform 0.3s ease;
        }
        
        .step-card:hover {
            transform: translateX(10px);
        }
        
        .step-number {
            background: linear-gradient(45deg, #3498db, #9b59b6);
            color: white;
            width: 80px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2rem;
            font-weight: bold;
            flex-shrink: 0;
        }
        
        .step-content {
            padding: 2rem;
            flex: 1;
        }
        
        .step-content h3 {
            color: #2c3e50;
            margin-bottom: 1rem;
            font-size: 1.3rem;
        }
        
        .step-content p {
            color: #7f8c8d;
            line-height: 1.6;
            margin-bottom: 1rem;
        }
        
        .step-content ul {
            color: #7f8c8d;
            margin-left: 1.5rem;
            margin-bottom: 1rem;
        }
        
        .step-content ol {
            color: #7f8c8d;
            margin-left: 1.5rem;
            margin-bottom: 1rem;
        }
        
        .code-block {
            background: #2c3e50;
            color: #ecf0f1;
            padding: 1.5rem;
            border-radius: 8px;
            margin: 1rem 0;
            font-family: 'Courier New', monospace;
            overflow-x: auto;
            border-left: 4px solid #3498db;
        }
        
        .code-block code {
            font-size: 0.9rem;
            line-height: 1.4;
            white-space: pre;
        }
        
        .note {
            background: linear-gradient(90deg, rgba(52, 152, 219, 0.1), rgba(155, 89, 182, 0.1));
            border-left: 4px solid #3498db;
            padding: 1rem;
            border-radius: 0 8px 8px 0;
            margin: 1rem 0;
            font-style: italic;
        }
        
        /* Examples Styles */
        .examples-section {
            margin: 4rem 0;
        }
        
        .example-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 2rem;
            margin-top: 2rem;
        }
        
        .example-card {
            background: white;
            padding: 2rem;
            border-radius: 15px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            transition: transform 0.3s ease;
        }
        
        .example-card:hover {
            transform: translateY(-5px);
        }
        
        .example-card h3 {
            color: #2c3e50;
            margin-bottom: 1rem;
        }
        
        /* Deployment Styles */
        .deployment-section {
            margin: 4rem 0;
        }
        
        .deployment-steps {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            margin-top: 2rem;
        }
        
        .deploy-card {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 2rem;
            border-radius: 15px;
            text-align: center;
        }
        
        .deploy-card h3 {
            margin-bottom: 1rem;
            font-size: 1.2rem;
        }
        
        .deploy-card .code-block {
            background: rgba(0,0,0,0.3);
            border-left: 4px solid white;
        }
        
        /* Resources Styles */
        .resources-section {
            margin: 4rem 0;
        }
        
        .resources-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin-top: 2rem;
        }
        
        .resource-card {
            background: white;
            padding: 2rem;
            border-radius: 15px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            text-align: center;
            transition: transform 0.3s ease;
        }
        
        .resource-card:hover {
            transform: translateY(-5px);
        }
        
        .resource-card h3 {
            color: #2c3e50;
            margin-bottom: 1rem;
        }
        
        .resource-card p {
            color: #7f8c8d;
            margin-bottom: 1.5rem;
        }
        
        .resource-link {
            display: inline-block;
            background: linear-gradient(45deg, #3498db, #9b59b6);
            color: white;
            padding: 0.8rem 1.5rem;
            text-decoration: none;
            border-radius: 25px;
            font-weight: bold;
            transition: transform 0.3s ease;
        }
        
        .resource-link:hover {
            transform: scale(1.05);
        }
        
        h2 {
            color: #2c3e50;
            text-align: center;
            margin-bottom: 2rem;
            font-size: 2.2rem;
        }
        
        /* Mobile Responsive */
        @media (max-width: 768px) {
            .nav-container {
                flex-direction: column;
                padding: 1rem;
            }
            
            .nav-menu {
                flex-wrap: wrap;
                justify-content: center;
                gap: 0.5rem;
                margin-top: 1rem;
            }
            
            .nav-link {
                padding: 0.8rem 1rem;
                font-size: 0.9rem;
            }
            
            .hero h1 {
                font-size: 2rem;
            }
            
            .features-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <div class="main-container">
        <h2 style="color: white; margin-bottom: 2rem; font-size: 2rem;">Click to Open New Website</h2>
        <button class="open-website-btn" onclick="openWebsite()">
            🚀 Launch Website
        </button>
    </div>
    
    <!-- New Website Content -->
    <div class="new-website" id="newWebsite">
        <nav class="navbar">
            <div class="nav-container">
                <a href="#" class="logo">Trigger.dev Guide</a>
                <ul class="nav-menu">
                    <li class="nav-item">
                        <a href="#home" class="nav-link">Home</a>
                    </li>
                    <li class="nav-item">
                        <a href="#tutorial" class="nav-link">Trigger.dev Tutorial</a>
                    </li>
                    <li class="nav-item">
                        <a href="#features" class="nav-link">Features</a>
                    </li>
                    <li class="nav-item">
                        <a href="#examples" class="nav-link">Examples</a>
                    </li>
                    <li class="nav-item">
                        <a href="#deployment" class="nav-link">Deployment</a>
                    </li>
                    <li class="nav-item">
                        <a href="#resources" class="nav-link">Resources</a>
                    </li>
                </ul>
                <button class="close-btn" onclick="closeWebsite()">✕ Close</button>
            </div>
        </nav>
        
        <div class="content">
            <div class="hero">
                <h1>Learn Trigger.dev - Made Easy! 🎯</h1>
                <p>Trigger.dev helps you run tasks in the background - like sending emails, processing images, or handling data - without your website slowing down. Think of it as a helpful assistant that does work behind the scenes!</p>
            </div>

            <!-- Tutorial Section -->
            <div id="tutorial" class="tutorial-section">
                <h2>🚀 Let's Get Started!</h2>
                <p class="section-intro">Follow these simple steps to set up Trigger.dev. Don't worry - it's easier than it looks! Each step takes just a few minutes.</p>

                <div class="tutorial-steps">
                    <div class="step-card">
                        <div class="step-number">1</div>
                        <div class="step-content">
                            <h3>📦 Install Trigger.dev</h3>
                            <p>First, let's add Trigger.dev to your project. Open your terminal and type this command:</p>
                            <div class="code-block">
                                <code>npm install @trigger.dev/sdk</code>
                            </div>
                            <p class="note">💡 This is like downloading an app - it adds Trigger.dev to your project!</p>
                        </div>
                    </div>

                    <div class="step-card">
                        <div class="step-number">2</div>
                        <div class="step-content">
                            <h3>🎯 Set Up Your Project</h3>
                            <p>Now let's tell your project to use Trigger.dev. Run this command:</p>
                            <div class="code-block">
                                <code>npx @trigger.dev/cli@latest init</code>
                            </div>
                            <p>This magic command will:</p>
                            <ul>
                                <li>✅ Create a special folder called <strong>/trigger</strong> for your tasks</li>
                                <li>✅ Make a config file to connect everything</li>
                                <li>✅ Give you an example to start with</li>
                            </ul>
                            <p class="note">🎉 Think of this like setting up your workspace - everything gets organized for you!</p>
                        </div>
                    </div>

                    <div class="step-card">
                        <div class="step-number">3</div>
                        <div class="step-content">
                            <h3>🔐 Get Your Secret Key</h3>
                            <p>Go to <strong>trigger.dev</strong> and create a free account. They'll give you a special key - like a password for your project.</p>
                            <p>Add this to your <strong>.env</strong> file:</p>
                            <div class="code-block">
                                <code>TRIGGER_SECRET_KEY=tr_dev_your_key_goes_here</code>
                            </div>
                            <p class="note">🔒 Keep this key secret! It's like the key to your house - don't share it!</p>
                        </div>
                    </div>

                    <div class="step-card">
                        <div class="step-number">4</div>
                        <div class="step-content">
                            <h3>🚦 Start the Engine</h3>
                            <p>Time to start Trigger.dev! Run this command:</p>
                            <div class="code-block">
                                <code>npx @trigger.dev/cli@latest dev</code>
                            </div>
                            <p>This starts a helper that:</p>
                            <ul>
                                <li>👀 Watches for changes in your tasks</li>
                                <li>🔗 Connects your computer to Trigger.dev</li>
                                <li>📊 Shows you helpful links to test things</li>
                            </ul>
                            <p class="note">🚀 Leave this running while you work - it's like keeping your car engine on!</p>
                        </div>
                    </div>

                    <div class="step-card">
                        <div class="step-number">5</div>
                        <div class="step-content">
                            <h3>✏️ Write Your First Task</h3>
                            <p>Let's create a simple task! Make a new file called <strong>hello-task.ts</strong> in your <strong>/trigger</strong> folder:</p>
                            <div class="code-block">
                                <code>// This is your first background task!
import { task } from "@trigger.dev/sdk/v3";

export const sayHello = task({
  id: "say-hello",
  run: async (payload: { name: string }) => {
    
    // This runs in the background
    console.log(`Hello, ${payload.name}!`);
    
    // Wait 3 seconds (like processing time)
    await new Promise(resolve => setTimeout(resolve, 3000));
    
    // Send back a result
    return {
      message: `Task completed for ${payload.name}!`,
      completedAt: new Date().toISOString()
    };
  },
});</code>
                            </div>
                            <p class="note">🎯 This task says hello and waits 3 seconds - perfect for learning!</p>
                        </div>
                    </div>

                    <div class="step-card">
                        <div class="step-number">6</div>
                        <div class="step-content">
                            <h3>🧪 Test It Out!</h3>
                            <p>Now let's see your task in action:</p>
                            <ol>
                                <li>🌐 Go to your Trigger.dev dashboard (the link was shown when you ran <code>dev</code>)</li>
                                <li>🔍 Find your "say-hello" task in the list</li>
                                <li>📝 Click "Test" and enter: <code>{"name": "Your Name"}</code></li>
                                <li>🚀 Press "Run test" and watch the magic happen!</li>
                            </ol>
                            <p class="note">🎉 You should see your task run and return a success message!</p>
                        </div>
                    </div>
                </div>

                <!-- What You Just Built -->
                <div class="achievement-card">
                    <h3>🎊 Congratulations! You just built your first background task!</h3>
                    <p>Here's what's awesome about what you created:</p>
                    <ul>
                        <li>✨ It runs separately from your main website</li>
                        <li>⏰ It can take as long as it needs (no timeouts!)</li>
                        <li>🔄 If it fails, Trigger.dev will try again automatically</li>
                        <li>📊 You can see logs and track progress in real-time</li>
                    </ul>
                </div>
            </div>

            <!-- Advanced Examples -->
            <div id="examples" class="examples-section">
                <h2>🛠️ Cool Things You Can Build</h2>
                <p class="section-intro">Once you understand the basics, here are some awesome things you can create with background tasks!</p>
                
                <div class="example-grid">
                    <div class="example-card">
                        <h3>📧 Send Emails Without Waiting</h3>
                        <p>When someone signs up, send them a welcome email in the background:</p>
                        <div class="code-block">
                            <code>export const sendWelcomeEmail = task({
  id: "welcome-email",
  run: async (user: { email: string, name: string }) => {
    
    // Send the email (this might take a few seconds)
    await sendEmail({
      to: user.email,
      subject: "Welcome!",
      body: `Hi ${user.name}, welcome to our app!`
    });
    
    return { emailSent: true };
  },
});</code>
                        </div>
                        <p class="note">💡 Your user doesn't have to wait for the email to be sent!</p>
                    </div>

                    <div class="example-card">
                        <h3>🤖 Generate AI Images</h3>
                        <p>Create cool images with AI in the background:</p>
                        <div class="code-block">
                            <code>export const createImage = task({
  id: "ai-image",
  run: async (prompt: { description: string }) => {
    
    // This might take 30+ seconds!
    const image = await openai.images.generate({
      prompt: prompt.description,
      size: "1024x1024"
    });
    
    return { 
      imageUrl: image.data[0].url,
      message: "Your image is ready!" 
    };
  },
});</code>
                        </div>
                        <p class="note">🎨 Perfect for AI art apps - no timeouts!</p>
                    </div>

                    <div class="example-card">
                        <h3>📊 Process Big Files</h3>
                        <p>Handle large CSV files or data processing:</p>
                        <div class="code-block">
                            <code>export const processData = task({
  id: "process-csv",
  run: async (file: { csvUrl: string }) => {
    
    // Download and process the file
    const data = await downloadCSV(file.csvUrl);
    const results = await analyzeData(data);
    await saveToDatabase(results);
    
    return { 
      processed: results.length + " records",
      summary: "Analysis complete!" 
    };
  },
});</code>
                        </div>
                        <p class="note">📈 Great for data analysis that takes time!</p>
                    </div>

                    <div class="example-card">
                        <h3>🔄 Daily Reports</h3>
                        <p>Automatically run tasks every day:</p>
                        <div class="code-block">
                            <code>export const dailyReport = task({
  id: "daily-report",
  run: async () => {
    
    // Collect today's data
    const sales = await getTodaysSales();
    const users = await getNewUsers();
    
    // Create and send report
    const report = createReport(sales, users);
    await emailReport(report);
    
    return { reportSent: true };
  },
});</code>
                        </div>
                        <p class="note">📅 Set it up once, runs automatically forever!</p>
                    </div>
                </div>
            </div>

            <!-- Deployment -->
            <div id="deployment" class="deployment-section">
                <h2>🚀 Ready to Go Live?</h2>
                <p class="section-intro">When you're happy with your tasks, here's how to put them online so they work 24/7!</p>
                
                <div class="deployment-steps">
                    <div class="deploy-card">
                        <h3>1️⃣ Deploy Your Tasks</h3>
                        <p>This uploads your tasks to Trigger.dev's servers:</p>
                        <div class="code-block">
                            <code>npx @trigger.dev/cli@latest deploy</code>
                        </div>
                        <p class="note">🌐 Now your tasks run in the cloud!</p>
                    </div>
                    
                    <div class="deploy-card">
                        <h3>2️⃣ Update Your Secret Key</h3>
                        <p>Use your production key (not the dev one):</p>
                        <div class="code-block">
                            <code>TRIGGER_SECRET_KEY=tr_prod_your_live_key</code>
                        </div>
                        <p class="note">🔒 Get this from your Trigger.dev dashboard!</p>
                    </div>
                    
                    <div class="deploy-card">
                        <h3>3️⃣ Monitor Everything</h3>
                        <p>Watch your tasks run live in the dashboard:</p>
                        <ul style="text-align: left; margin-top: 1rem;">
                            <li>✅ See successful runs</li>
                            <li>❌ Catch any errors</li>
                            <li>📊 Track performance</li>
                            <li>🔍 View detailed logs</li>
                        </ul>
                        <p class="note">📱 You can even get notifications on your phone!</p>
                    </div>
                </div>
            </div>
            
            <div class="features-grid">
                <div class="feature-card">
                    <div class="feature-icon">⏰</div>
                    <h3>No Time Limits</h3>
                    <p>Your tasks can run for hours if needed - perfect for AI processing, file uploads, or data analysis. No more worrying about timeouts!</p>
                </div>
                
                <div class="feature-card">
                    <div class="feature-icon">🔄</div>
                    <h3>Auto-Retry Magic</h3>
                    <p>If something goes wrong, Trigger.dev automatically tries again. Your tasks will complete even if there are temporary issues!</p>
                </div>
                
                <div class="feature-card">
                    <div class="feature-icon">👨‍💻</div>
                    <h3>Write Normal Code</h3>
                    <p>No need to learn new languages or complex setups. Just write JavaScript/TypeScript like you normally do!</p>
                </div>
                
                <div class="feature-card">
                    <div class="feature-icon">📊</div>
                    <h3>See Everything Live</h3>
                    <p>Watch your tasks running in real-time with detailed logs. Know exactly what's happening and when!</p>
                </div>
                
                <div class="feature-card">
                    <div class="feature-icon">🤖</div>
                    <h3>AI Made Simple</h3>
                    <p>Built-in connections to OpenAI, Claude, and other AI services. Build smart apps without the complexity!</p>
                </div>
                
                <div class="feature-card">
                    <div class="feature-icon">💰</div>
                    <h3>Free to Start</h3>
                    <p>Get started for free! Perfect for learning, prototyping, and small projects. Upgrade when you're ready to scale!</p>
                </div>
            </div>

            <!-- Resources Section -->
            <div id="resources" class="resources-section">
                <h2>📚 Need More Help?</h2>
                <p class="section-intro">Here are the best places to learn more and get help when you need it!</p>
                
                <div class="resources-grid">
                    <div class="resource-card">
                        <h3>📖 Official Docs</h3>
                        <p>Step-by-step guides and complete examples for everything!</p>
                        <a href="#" class="resource-link">Read the Docs</a>
                    </div>
                    <div class="resource-card">
                        <h3>💬 Friendly Community</h3>
                        <p>Join 5000+ developers who are always ready to help!</p>
                        <a href="#" class="resource-link">Join Discord</a>
                    </div>
                    <div class="resource-card">
                        <h3>🎥 Video Tutorials</h3>
                        <p>Watch and learn with easy-to-follow video guides!</p>
                        <a href="#" class="resource-link">Watch Videos</a>
                    </div>
                    <div class="resource-card">
                        <h3>⭐ GitHub</h3>
                        <p>See the code, report bugs, or contribute to the project!</p>
                        <a href="#" class="resource-link">View on GitHub</a>
                    </div>
                </div>
            </div>
            
            <!-- FAQ Section -->
            <div class="faq-section">
                <h2>🤔 Common Questions</h2>
                
                <div class="faq-grid">
                    <div class="faq-card">
                        <h3>❓ What exactly is a "background task"?</h3>
                        <p>It's work that happens behind the scenes while your users continue using your app. Like sending emails, processing images, or analyzing data - stuff that might take a while but shouldn't make users wait!</p>
                    </div>
                    
                    <div class="faq-card">
                        <h3>💸 Is it really free?</h3>
                        <p>Yes! You get 1,000 task runs per month for free. That's plenty for learning and small projects. Only pay when you need more!</p>
                    </div>
                    
                    <div class="faq-card">
                        <h3>🏠 Can I run it on my own servers?</h3>
                        <p>Absolutely! Trigger.dev is open source. You can run it anywhere you want - your computer, your servers, or use their cloud service!</p>
                    </div>
                    
                    <div class="faq-card">
                        <h3>🤝 What if I need help?</h3>
                        <p>The community is super helpful! Join the Discord, check the docs, or ask questions on GitHub. The team responds quickly!</p>
                    </div>
                </div>
            </div>
        </div>
    </div>
    
    <script>
        function openWebsite() {
            const newWebsite = document.getElementById('newWebsite');
            newWebsite.style.display = 'block';
            document.body.style.overflow = 'hidden';
            
            // Add smooth entrance animation
            newWebsite.style.opacity = '0';
            newWebsite.style.transform = 'scale(0.95)';
            
            setTimeout(() => {
                newWebsite.style.transition = 'all 0.3s ease';
                newWebsite.style.opacity = '1';
                newWebsite.style.transform = 'scale(1)';
            }, 10);
        }
        
        function closeWebsite() {
            const newWebsite = document.getElementById('newWebsite');
            newWebsite.style.transition = 'all 0.3s ease';
            newWebsite.style.opacity = '0';
            newWebsite.style.transform = 'scale(0.95)';
            
            setTimeout(() => {
                newWebsite.style.display = 'none';
                document.body.style.overflow = 'auto';
            }, 300);
        }
        
        // Smooth scrolling for navigation links
        document.querySelectorAll('.nav-link').forEach(link => {
            link.addEventListener('click', function(e) {
                e.preventDefault();
                
                // Add active state visual feedback
                document.querySelectorAll('.nav-link').forEach(l => l.style.background = '');
                this.style.background = 'rgba(52, 152, 219, 0.3)';
                
                setTimeout(() => {
                    this.style.background = '';
                }, 2000);
            });
        });
        
        // Add some interactive effects
        document.querySelectorAll('.feature-card').forEach(card => {
            card.addEventListener('mouseenter', function() {
                this.style.transform = 'translateY(-10px) scale(1.02)';
            });
            
            card.addEventListener('mouseleave', function() {
                this.style.transform = 'translateY(0) scale(1)';
            });
        });
    </script>
</body>
</html>
