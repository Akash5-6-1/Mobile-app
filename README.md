# Mobile-app
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Low-Fidelity Mobile Wireframe - Task 1</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Courier New', Courier, monospace;
    }
    body {
      background-color: #e5e5e5;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      padding: 20px;
    }
    /* Mobile Frame */
    .phone-frame {
      width: 360px;
      height: 720px;
      background: #ffffff;
      border: 4px solid #333333;
      border-radius: 30px;
      display: flex;
      flex-direction: column;
      overflow: hidden;
      box-shadow: 0 10px 25px rgba(0,0,0,0.1);
    }
    /* Top Header */
    .header {
      padding: 20px;
      border-bottom: 2px dashed #999;
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: #f9f9f9;
    }
    .placeholder-box {
      border: 2px solid #666;
      background: #eeeeee;
      display: flex;
      align-items: center;
      justify-content: center;
      color: #444;
      font-size: 12px;
      text-align: center;
    }
    /* Screen Content Area */
    .screen {
      flex: 1;
      padding: 20px;
      overflow-y: auto;
      display: none;
    }
    .screen.active {
      display: block;
    }
    h2 {
      font-size: 18px;
      margin-bottom: 12px;
      border-bottom: 1px solid #333;
      padding-bottom: 4px;
    }
    p {
      font-size: 13px;
      color: #555;
      margin-bottom: 16px;
      line-height: 1.4;
    }
    /* Wireframe UI Components */
    .card {
      border: 2px solid #555;
      padding: 12px;
      margin-bottom: 12px;
      background: #fafafa;
    }
    .card-title {
      font-weight: bold;
      margin-bottom: 6px;
    }
    .btn {
      display: block;
      width: 100%;
      padding: 12px;
      border: 2px solid #333;
      background: #dddddd;
      font-weight: bold;
      cursor: pointer;
      text-align: center;
      margin-top: 10px;
    }
    .btn:hover {
      background: #cccccc;
    }
    .input-field {
      width: 100%;
      padding: 10px;
      border: 2px dashed #666;
      margin-bottom: 12px;
      background: #fff;
    }
    /* Bottom Navigation */
    .bottom-nav {
      display: flex;
      border-top: 2px solid #333;
      background: #f4f4f4;
    }
    .nav-item {
      flex: 1;
      padding: 14px 0;
      text-align: center;
      font-size: 12px;
      font-weight: bold;
      cursor: pointer;
      border-right: 1px solid #ccc;
    }
    .nav-item:last-child {
      border-right: none;
    }
    .nav-item.active-tab {
      background: #333;
      color: #fff;
    }
  </style>
</head>
<body>

  <div class="phone-frame">
    <!-- Top Bar -->
    <div class="header">
      <div class="placeholder-box" style="width: 40px; height: 40px;">LOGO</div>
      <strong>[APP NAME]</strong>
      <div class="placeholder-box" style="width: 35px; height: 35px; border-radius: 50%;">USR</div>
    </div>

    <!-- Screen 1: Onboarding / Home -->
    <div id="home" class="screen active">
      <h2>1. Dashboard Wireframe</h2>
      <p>User Goal: Quickly view daily priorities and progress.</p>
      
      <div class="placeholder-box" style="height: 110px; margin-bottom: 16px;">
        [SUMMARY BANNER / PROGRESS CHART]
      </div>

      <div class="card">
        <div class="card-title">[ ] Task Item 01</div>
        <p style="margin:0;">Category Tag • Due Today</p>
      </div>

      <div class="card">
        <div class="card-title">[ ] Task Item 02</div>
        <p style="margin:0;">Category Tag • Due Tomorrow</p>
      </div>

      <button class="btn" onclick="switchScreen('create')">+ ADD NEW TASK</button>
    </div>

    <!-- Screen 2: User Flow Action -->
    <div id="create" class="screen">
      <h2>2. Create Task Flow</h2>
      <p>User Goal: Input task details with minimal friction.</p>

      <label><strong>Task Title</strong></label>
      <input type="text" class="input-field" placeholder="[Enter task name...]" />

      <label><strong>Description</strong></label>
      <textarea class="input-field" rows="3" placeholder="[Enter notes...]"></textarea>

      <div class="placeholder-box" style="height: 50px; margin-bottom: 12px;">
        [DATE & PRIORITY SELECTOR]
      </div>

      <button class="btn" onclick="switchScreen('home')">SAVE & RETURN</button>
    </div>

    <!-- Screen 3: User Profile / Settings -->
    <div id="profile" class="screen">
      <h2>3. User Profile</h2>
      <p>User Goal: Manage preferences and notifications.</p>

      <div class="placeholder-box" style="width: 80px; height: 80px; border-radius: 50%; margin: 0 auto 16px;">
        [AVATAR]
      </div>

      <div class="card">[Setting Option 1: Notifications]</div>
      <div class="card">[Setting Option 2: Theme]</div>
      <div class="card">[Setting Option 3: Export Data]</div>
    </div>

    <!-- Bottom Navigation -->
    <div class="bottom-nav">
      <div class="nav-item active-tab" onclick="switchScreen('home', this)">HOME</div>
      <div class="nav-item" onclick="switchScreen('create', this)">CREATE</div>
      <div class="nav-item" onclick="switchScreen('profile', this)">PROFILE</div>
    </div>
  </div>

  <script>
    function switchScreen(screenId, navElement) {
      document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
      document.getElementById(screenId).classList.add('active');

      if (navElement) {
        document.querySelectorAll('.nav-item').forEach(n => n.classList.remove('active-tab'));
        navElement.classList.add('active-tab');
      }
    }
  </script>

</body>
</html>
