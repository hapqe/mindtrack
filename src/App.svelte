<script>
  import { onMount } from 'svelte';
  import { fade } from 'svelte/transition';
  import { 
    Brain, 
    History, 
    Download, 
    Heart, 
    Moon, 
    CheckCircle,
    Calendar,
    TrendingUp,
    Play,
    Pause,
    RotateCcw,
    Plus,
    Clock,
    Settings,
    Smile,
    Frown,
    Meh,
    Laugh,
    Bed,
    Sunrise,
    Sunset,
    Zap,
    Cloud
  } from 'lucide-svelte';

  let showHistory = false;
  let showMoodInput = false;
  let meditationData = [];
  let todayMeditated = false;
  let currentMood = '';
  let currentSleepQuality = '';
  let backgroundHue = 220;
  let animationId;
  
  // Timer states
  let isTimerActive = false;
  let timerDuration = 5 * 60; // 5 minutes in seconds
  let timeRemaining = 5 * 60;
  let timerInterval = null;
  let currentSession = null;
  let updateTrigger = 0; // Force reactivity

  // Load data from cookies on mount
  onMount(() => {
    loadData();
    startBackgroundAnimation();
    return () => {
      if (animationId) cancelAnimationFrame(animationId);
      if (timerInterval) clearInterval(timerInterval);
    };
  });

  function startBackgroundAnimation() {
    function animate() {
      backgroundHue = (backgroundHue + 0.2) % 360;
      animationId = requestAnimationFrame(animate);
    }
    animate();
  }

  function loadData() {
    const stored = document.cookie
      .split('; ')
      .find(row => row.startsWith('meditationData='));
    
    if (stored) {
      try {
        const data = JSON.parse(decodeURIComponent(stored.split('=')[1]));
        meditationData = data || [];
        
        // Check if today is already marked as meditated
        const today = new Date().toDateString();
        todayMeditated = meditationData.some(entry => 
          new Date(entry.date).toDateString() === today && entry.meditated
        );
      } catch (e) {
        console.error('Error loading meditation data:', e);
        meditationData = [];
      }
    }
  }

  function saveData() {
    const dataString = encodeURIComponent(JSON.stringify(meditationData));
    document.cookie = `meditationData=${dataString}; path=/; max-age=${60 * 60 * 24 * 365}`;
  }

  function startTimer() {
    if (!isTimerActive) {
      isTimerActive = true;
      currentSession = {
        startTime: new Date().toISOString(),
        duration: timerDuration,
        completed: false
      };
      
      timerInterval = setInterval(() => {
        timeRemaining--;
        if (timeRemaining <= 0) {
          completeTimer();
        }
      }, 1000);
    }
  }

  function pauseTimer() {
    if (isTimerActive) {
      isTimerActive = false;
      clearInterval(timerInterval);
    }
  }

  function resetTimer() {
    isTimerActive = false;
    clearInterval(timerInterval);
    timeRemaining = timerDuration;
    currentSession = null;
  }

  function addTime() {
    if (!isTimerActive) {
      // Cycle through 5, 10, 15, 20, 25, 30 minutes, then back to 5
      const currentMinutes = Math.floor(timeRemaining / 60);
      
      if (currentMinutes >= 30) {
        timeRemaining = 5 * 60;
        timerDuration = 5 * 60;
      } else {
        timeRemaining = timeRemaining + 300;
        timerDuration = timerDuration + 300;
      }
      
      // Force reactivity update
      updateTrigger++;
    }
  }

  function completeTimer() {
    isTimerActive = false;
    clearInterval(timerInterval);
    
    if (currentSession) {
      currentSession.completed = true;
      currentSession.endTime = new Date().toISOString();
      currentSession.actualDuration = timerDuration - timeRemaining;
    }
    
    // Mark meditation as complete
    const today = new Date().toDateString();
    const existingIndex = meditationData.findIndex(entry => 
      new Date(entry.date).toDateString() === today
    );

    if (existingIndex >= 0) {
      meditationData[existingIndex].meditated = true;
      meditationData[existingIndex].session = currentSession;
    } else {
      meditationData.push({
        date: new Date().toISOString(),
        meditated: true,
        mood: '',
        sleepQuality: '',
        session: currentSession
      });
    }

    todayMeditated = true;
    saveData();
    
    // Show mood input for previous day if there's previous data
    const yesterday = new Date();
    yesterday.setDate(yesterday.getDate() - 1);
    const yesterdayString = yesterday.toDateString();
    const yesterdayEntry = meditationData.find(entry => 
      new Date(entry.date).toDateString() === yesterdayString
    );
    
    if (yesterdayEntry && (!yesterdayEntry.mood || !yesterdayEntry.sleepQuality)) {
      showMoodInput = true;
    }
  }

  function showMoodTracking() {
    showMoodInput = true;
  }

  function saveMoodAndSleep() {
    const yesterday = new Date();
    yesterday.setDate(yesterday.getDate() - 1);
    const yesterdayString = yesterday.toDateString();
    const yesterdayEntry = meditationData.find(entry => 
      new Date(entry.date).toDateString() === yesterdayString
    );

    if (yesterdayEntry) {
      yesterdayEntry.mood = currentMood;
      yesterdayEntry.sleepQuality = currentSleepQuality;
      saveData();
    }

    showMoodInput = false;
    currentMood = '';
    currentSleepQuality = '';
  }

  function exportData() {
    const dataStr = JSON.stringify(meditationData, null, 2);
    const dataBlob = new Blob([dataStr], { type: 'application/json' });
    const url = URL.createObjectURL(dataBlob);
    const link = document.createElement('a');
    link.href = url;
    link.download = `meditation-data-${new Date().toISOString().split('T')[0]}.json`;
    link.click();
    URL.revokeObjectURL(url);
  }

  function getStreak() {
    let streak = 0;
    const sortedData = [...meditationData].sort((a, b) => new Date(b.date) - new Date(a.date));
    
    for (let i = 0; i < sortedData.length; i++) {
      const entryDate = new Date(sortedData[i].date);
      const expectedDate = new Date();
      expectedDate.setDate(expectedDate.getDate() - i);
      
      if (entryDate.toDateString() === expectedDate.toDateString() && sortedData[i].meditated) {
        streak++;
      } else {
        break;
      }
    }
    
    return streak;
  }

  function getMoodIcon(mood) {
    switch (mood) {
      case 'excellent': return Laugh;
      case 'good': return Smile;
      case 'okay': return Meh;
      case 'poor': return Frown;
      case 'terrible': return Frown;
      default: return null;
    }
  }

  function getSleepIcon(quality) {
    switch (quality) {
      case 'excellent': return Sunrise;
      case 'good': return Zap;
      case 'okay': return Moon;
      case 'poor': return Sunset;
      case 'terrible': return Cloud;
      default: return null;
    }
  }

  const moodOptions = [
    { value: 'excellent', label: 'Excellent', icon: Laugh },
    { value: 'good', label: 'Good', icon: Smile },
    { value: 'okay', label: 'Okay', icon: Meh },
    { value: 'poor', label: 'Poor', icon: Frown },
    { value: 'terrible', label: 'Terrible', icon: Frown }
  ];

  const sleepOptions = [
    { value: 'excellent', label: 'Excellent', icon: Sunrise },
    { value: 'good', label: 'Good', icon: Zap },
    { value: 'okay', label: 'Okay', icon: Moon },
    { value: 'poor', label: 'Poor', icon: Sunset },
    { value: 'terrible', label: 'Terrible', icon: Cloud }
  ];

  function formatTime(seconds) {
    const mins = Math.floor(seconds / 60);
    const secs = seconds % 60;
    return `${mins.toString().padStart(2, '0')}:${secs.toString().padStart(2, '0')}`;
  }

  function getTimerMinutes() {
    return Math.floor(timeRemaining / 60);
  }

  function getTimerSeconds() {
    return timeRemaining % 60;
  }

  $: streak = getStreak();
  $: sortedHistory = [...meditationData].sort((a, b) => new Date(b.date) - new Date(a.date));
  $: timerMinutes = getTimerMinutes();
  $: timerSeconds = getTimerSeconds();
  $: timerProgress = ((timerDuration - timeRemaining) / timerDuration) * 100;
  
  // Force reactivity when updateTrigger changes
  $: if (updateTrigger) {
    // This block will run whenever updateTrigger changes
    console.log('Timer updated:', { timeRemaining, timerMinutes });
  }
</script>

<div class="app" style="--bg-hue: {backgroundHue}deg;">
  <div class="background-sphere"></div>
  
  <main class="container">
    {#if !showHistory}
      <!-- Main Interface -->
      <div class="main-interface" in:fade={{ duration: 300 }}>
        <header class="header">
          <h1 class="title">
            <Brain class="title-icon" />
            MindTrack
          </h1>
          <p class="subtitle">Your meditation journey</p>
        </header>

        <div class="stats">
          <div class="stat-card">
            <TrendingUp class="stat-icon" />
            <div class="stat-content">
              <div class="stat-number">{streak}</div>
              <div class="stat-label">Day Streak</div>
            </div>
          </div>
          <div class="stat-card">
            <Calendar class="stat-icon" />
            <div class="stat-content">
              <div class="stat-number">{meditationData.filter(entry => entry.meditated).length}</div>
              <div class="stat-label">Total Days</div>
            </div>
          </div>
        </div>

        <div class="meditation-section">
          {#if !todayMeditated && !isTimerActive}
            <!-- Timer Setup -->
            <div class="timer-setup">
              <div class="timer-display">
                <button class="timer-number" on:click={addTime}>
                  {timerMinutes < 10 ? timerMinutes : timerMinutes.toString().padStart(2, '0')}
                </button>
              </div>
              
              <div class="timer-controls">
                <button class="timer-btn primary" on:click={startTimer}>
                  <Play class="btn-icon" />
                  <span>Start Meditation</span>
                </button>
              </div>
            </div>
          {:else if isTimerActive}
            <!-- Active Timer -->
            <div class="active-timer">
              <div class="timer-circle">
                <svg class="timer-ring" viewBox="0 0 100 100">
                  <circle
                    cx="50"
                    cy="50"
                    r="45"
                    fill="none"
                    stroke="rgba(255, 255, 255, 0.1)"
                    stroke-width="8"
                  />
                  <circle
                    cx="50"
                    cy="50"
                    r="45"
                    fill="none"
                    stroke="hsl(var(--bg-hue), 70%, 60%)"
                    stroke-width="8"
                    stroke-linecap="round"
                    stroke-dasharray={`${2 * Math.PI * 45}`}
                    stroke-dashoffset={`${2 * Math.PI * 45 * (1 - timerProgress / 100)}`}
                    class="progress-ring"
                  />
                </svg>
                <div class="timer-content">
                  <div class="timer-number active">
                    {timerMinutes < 10 ? timerMinutes : timerMinutes.toString().padStart(2, '0')}
                  </div>
                </div>
  </div>

              <div class="timer-controls">
                <button class="timer-btn danger" on:click={resetTimer}>
                  <RotateCcw class="btn-icon" />
                  <span>Reset</span>
                </button>
              </div>
            </div>
          {:else}
            <!-- Meditation Complete -->
            <div class="meditation-complete">
              <CheckCircle class="complete-icon" />
              <span>Meditation complete for today!</span>
              {#if currentSession}
                <div class="session-info">
                  <Clock class="session-icon" />
                  <span>Session: {formatTime(currentSession.actualDuration)}</span>
                </div>
              {/if}
            </div>
          {/if}
        </div>

        <div class="actions">
          <button class="action-btn" on:click={() => showHistory = true}>
            <History class="btn-icon" />
            <span>History</span>
          </button>
          <button class="action-btn" on:click={showMoodTracking}>
            <Settings class="btn-icon" />
            <span>Track Yesterday</span>
          </button>
        </div>
      </div>

      <!-- Mood Input Modal -->
      {#if showMoodInput}
        <div class="modal-overlay" on:click={() => showMoodInput = false} on:keydown={(e) => e.key === 'Escape' && (showMoodInput = false)} role="button" tabindex="0">
          <div class="modal" on:click|stopPropagation role="dialog" aria-modal="true" aria-labelledby="modal-title" tabindex="-1">
            <h3 id="modal-title">How was yesterday?</h3>
            <p>Help us track your mood and sleep quality from yesterday.</p>
            
            <div class="input-group">
              <label>
                <Heart class="input-icon" />
                How was your mood yesterday?
              </label>
              <div class="icon-selector">
                {#each moodOptions as option}
                  <button 
                    class="icon-option {currentMood === option.value ? 'selected' : ''}"
                    on:click={() => currentMood = option.value}
                  >
                    <svelte:component this={option.icon} class="option-icon" />
                    <span class="option-label">{option.label}</span>
                  </button>
                {/each}
              </div>
            </div>

            <div class="input-group">
              <label>
                <Moon class="input-icon" />
                How was your sleep quality yesterday?
              </label>
              <div class="icon-selector">
                {#each sleepOptions as option}
                  <button 
                    class="icon-option {currentSleepQuality === option.value ? 'selected' : ''}"
                    on:click={() => currentSleepQuality = option.value}
                  >
                    <svelte:component this={option.icon} class="option-icon" />
                    <span class="option-label">{option.label}</span>
                  </button>
                {/each}
              </div>
            </div>

            <div class="modal-actions">
              <button class="btn-secondary" on:click={() => showMoodInput = false}>
                Skip
              </button>
              <button 
                class="btn-primary" 
                on:click={saveMoodAndSleep}
                disabled={!currentMood || !currentSleepQuality}
              >
                Save
              </button>
            </div>
          </div>
        </div>
      {/if}
    {:else}
      <!-- History Interface -->
      <div class="history-interface" in:fade={{ duration: 300 }}>
        <header class="history-header">
          <button class="back-btn" on:click={() => showHistory = false}>
            ← Back
          </button>
          <h2>Meditation History</h2>
          <button class="export-btn" on:click={exportData}>
            <Download class="btn-icon" />
            Export
          </button>
        </header>

        <div class="history-list">
          {#each sortedHistory as entry (entry.date)}
            <div class="history-entry">
              <div class="entry-date">
                {new Date(entry.date).toLocaleDateString('en-US', { 
                  weekday: 'long', 
                  year: 'numeric', 
                  month: 'long', 
                  day: 'numeric' 
                })}
              </div>
              <div class="entry-status">
                {#if entry.meditated}
                  <CheckCircle class="status-icon success" />
                  <span>Meditated</span>
                {:else}
                  <span class="no-meditation">No meditation</span>
                {/if}
              </div>
              {#if entry.session}
                <div class="session-details">
                  <div class="detail-item">
                    <Clock class="detail-icon" />
                    <span>Session: {formatTime(entry.session.actualDuration || entry.session.duration)}</span>
                  </div>
                </div>
              {/if}
              {#if entry.mood || entry.sleepQuality}
                <div class="entry-details">
                  {#if entry.mood}
                    <div class="detail-item">
                      <Heart class="detail-icon" />
                      <span>Mood:</span>
                      <svelte:component this={getMoodIcon(entry.mood)} class="mood-sleep-icon" />
                    </div>
                  {/if}
                  {#if entry.sleepQuality}
                    <div class="detail-item">
                      <Moon class="detail-icon" />
                      <span>Sleep:</span>
                      <svelte:component this={getSleepIcon(entry.sleepQuality)} class="mood-sleep-icon" />
                    </div>
                  {/if}
                </div>
              {/if}
            </div>
          {:else}
            <div class="empty-state">
              <Calendar class="empty-icon" />
              <p>No meditation history yet</p>
              <p class="empty-subtitle">Start your journey by marking your first meditation!</p>
            </div>
          {/each}
        </div>
      </div>
    {/if}
</main>
</div>

<style>
  .app {
    min-height: 100vh;
    background: linear-gradient(135deg, 
      hsl(var(--bg-hue), 70%, 8%) 0%,
      hsl(var(--bg-hue), 60%, 12%) 50%,
      hsl(var(--bg-hue), 70%, 8%) 100%);
    position: relative;
    overflow: hidden;
  }

  .background-sphere {
    position: fixed;
    top: 50%;
    left: 50%;
    width: 600px;
    height: 600px;
    border-radius: 50%;
    background: radial-gradient(circle at 30% 30%, 
      hsl(var(--bg-hue), 80%, 25%) 0%,
      hsl(var(--bg-hue), 60%, 15%) 40%,
      hsl(var(--bg-hue), 40%, 8%) 70%,
      transparent 100%);
    transform: translate(-50%, -50%);
    opacity: 0.6;
    filter: blur(40px);
    animation: pulse 8s ease-in-out infinite;
  }

  @keyframes pulse {
    0%, 100% { 
      transform: translate(-50%, -50%) scale(1);
      opacity: 0.6;
    }
    50% { 
      transform: translate(-50%, -50%) scale(1.1);
      opacity: 0.8;
    }
  }

  .container {
    position: relative;
    z-index: 1;
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 2rem;
    max-width: 800px;
    margin: 0 auto;
  }

  .main-interface {
    width: 100%;
    text-align: center;
    animation: slideInUp 0.6s ease-out;
    position: relative;
    height: 100vh;
    display: flex;
    flex-direction: column;
  }

  @keyframes slideInUp {
    from {
      opacity: 0;
      transform: translateY(30px);
    }
    to {
      opacity: 1;
      transform: translateY(0);
    }
  }

  .header {
    position: absolute;
    top: 2rem;
    left: 50%;
    transform: translateX(-50%);
    width: 100%;
  }

  .title {
    font-size: 3rem;
    font-weight: 300;
    margin: 0 0 0.5rem 0;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 1rem;
    color: hsl(var(--bg-hue), 50%, 85%);
    text-shadow: 0 0 20px hsl(var(--bg-hue), 60%, 50%);
  }

  .title-icon {
    width: 3rem;
    height: 3rem;
    color: hsl(var(--bg-hue), 70%, 70%);
    filter: drop-shadow(0 0 10px hsl(var(--bg-hue), 60%, 50%));
  }

  .subtitle {
    font-size: 1.2rem;
    color: hsl(var(--bg-hue), 30%, 60%);
    margin: 0;
    font-weight: 300;
  }

  .stats {
    display: flex;
    justify-content: center;
    gap: 2rem;
    width: 100%;
    position: absolute;
    top: 10rem;
    left: 50%;
    transform: translateX(-50%);
  }

  .stat-card {
    background: rgba(255, 255, 255, 0.05);
    backdrop-filter: blur(10px);
    border: 1px solid rgba(255, 255, 255, 0.1);
    border-radius: 20px;
    padding: 1.5rem;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 0.5rem;
    transition: all 0.3s ease;
    flex: 1;
    max-width: 200px;
  }

  .stat-card:hover {
    transform: translateY(-5px);
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
  }

  .stat-icon {
    width: 2rem;
    height: 2rem;
    color: hsl(var(--bg-hue), 60%, 70%);
  }

  .stat-number {
    font-size: 2rem;
    font-weight: 600;
    color: hsl(var(--bg-hue), 50%, 90%);
  }

  .stat-label {
    font-size: 0.9rem;
    color: hsl(var(--bg-hue), 30%, 60%);
    text-align: center;
  }

  .stat-content {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.25rem;
  }

  .meditation-section {
    position: absolute;
    top: 60%;
    left: 50%;
    transform: translate(-50%, -50%);
    width: 100%;
  }

  /* Timer Setup Styles */
  .timer-setup {
    text-align: center;
  }

  .timer-display {
    margin-bottom: 3rem;
  }

  .timer-number {
    font-size: 6rem;
    font-weight: 300;
    color: hsl(var(--bg-hue), 50%, 90%);
    text-shadow: 0 0 30px hsl(var(--bg-hue), 60%, 50%);
    cursor: pointer;
    transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
    user-select: none;
    margin-bottom: 2rem;
    background: none;
    border: none;
    padding: 0;
    font-family: inherit;
  }

  .timer-number:hover {
    transform: scale(1.1);
    color: hsl(var(--bg-hue), 70%, 95%);
    text-shadow: 0 0 40px hsl(var(--bg-hue), 70%, 60%);
  }

  .timer-number.active {
    color: hsl(var(--bg-hue), 70%, 95%);
    text-shadow: 0 0 50px hsl(var(--bg-hue), 70%, 70%);
    animation: pulseGlow 2s ease-in-out infinite;
  }

  @keyframes pulseGlow {
    0%, 100% { 
      text-shadow: 0 0 50px hsl(var(--bg-hue), 70%, 70%);
      transform: scale(1);
    }
    50% { 
      text-shadow: 0 0 60px hsl(var(--bg-hue), 80%, 80%);
      transform: scale(1.05);
    }
  }


  .timer-unit {
    font-size: 2rem;
    font-weight: 500;
    color: hsl(var(--bg-hue), 40%, 70%);
    margin-left: 0.5rem;
    align-self: flex-end;
    padding-bottom: 0.5rem;
  }

  .timer-label {
    font-size: 1.2rem;
    color: hsl(var(--bg-hue), 30%, 60%);
    font-weight: 300;
  }

  .timer-controls {
    display: flex;
    gap: 1rem;
    justify-content: center;
  }

  .timer-btn {
    border: none;
    border-radius: 25px;
    padding: 1rem 2rem;
    font-size: 1.1rem;
    font-weight: 500;
    cursor: pointer;
    display: flex;
    align-items: center;
    gap: 0.5rem;
    transition: all 0.3s ease;
    backdrop-filter: blur(10px);
  }

  .timer-btn.primary {
    background: linear-gradient(135deg, 
      hsl(var(--bg-hue), 70%, 50%) 0%,
      hsl(var(--bg-hue), 60%, 40%) 100%);
    color: white;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
  }

  .timer-btn.primary:hover {
    transform: translateY(-3px);
    box-shadow: 0 15px 40px rgba(0, 0, 0, 0.4);
  }

  .timer-btn.secondary {
    background: rgba(255, 255, 255, 0.1);
    border: 1px solid rgba(255, 255, 255, 0.2);
    color: hsl(var(--bg-hue), 50%, 80%);
  }

  .timer-btn.secondary:hover {
    background: rgba(255, 255, 255, 0.15);
    transform: translateY(-2px);
  }

  .timer-btn.danger {
    background: rgba(239, 68, 68, 0.2);
    border: 1px solid rgba(239, 68, 68, 0.3);
    color: #ef4444;
  }

  .timer-btn.danger:hover {
    background: rgba(239, 68, 68, 0.3);
    transform: translateY(-2px);
  }

  /* Active Timer Styles */
  .active-timer {
    text-align: center;
  }

  .timer-circle {
    position: relative;
    width: 250px;
    height: 250px;
    margin: 0 auto 3rem;
  }

  .timer-ring {
    width: 100%;
    height: 100%;
    transform: rotate(-90deg);
  }

  .progress-ring {
    transition: stroke-dashoffset 1s ease-in-out;
  }

  .timer-content {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    text-align: center;
  }

  .timer-content .timer-number {
    margin-bottom: 0.5rem;
  }

  .meditation-complete {
    background: rgba(34, 197, 94, 0.2);
    border: 1px solid rgba(34, 197, 94, 0.3);
    border-radius: 50px;
    padding: 1.5rem 3rem;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 1rem;
    margin: 0 auto;
    color: #22c55e;
    font-size: 1.3rem;
    font-weight: 500;
  }

  .session-info {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    font-size: 1rem;
    font-weight: 400;
    opacity: 0.8;
  }

  .session-icon {
    width: 1.2rem;
    height: 1.2rem;
  }

  .complete-icon {
    width: 2rem;
    height: 2rem;
  }

  .actions {
    display: flex;
    justify-content: center;
    gap: 1rem;
    position: absolute;
    bottom: 2rem;
    left: 50%;
    transform: translateX(-50%);
    width: 100%;
  }

  .action-btn {
    background: rgba(255, 255, 255, 0.1);
    border: 1px solid rgba(255, 255, 255, 0.2);
    border-radius: 25px;
    padding: 1rem 2rem;
    color: hsl(var(--bg-hue), 50%, 80%);
    cursor: pointer;
    display: flex;
    align-items: center;
    gap: 0.5rem;
    transition: all 0.3s ease;
    backdrop-filter: blur(10px);
  }

  .action-btn:hover {
    background: rgba(255, 255, 255, 0.15);
    transform: translateY(-2px);
  }

  .btn-icon {
    width: 1.2rem;
    height: 1.2rem;
  }

  /* Modal Styles */
  .modal-overlay {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: rgba(0, 0, 0, 0.7);
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 1000;
    backdrop-filter: blur(5px);
  }

  .modal {
    background: linear-gradient(135deg, 
      hsl(var(--bg-hue), 60%, 12%) 0%,
      hsl(var(--bg-hue), 50%, 15%) 100%);
    border: 1px solid rgba(255, 255, 255, 0.1);
    border-radius: 20px;
    padding: 2rem;
    width: 90%;
    max-width: 500px;
    backdrop-filter: blur(20px);
    animation: modalSlideIn 0.3s ease-out;
  }

  @keyframes modalSlideIn {
    from {
      opacity: 0;
      transform: scale(0.9) translateY(20px);
    }
    to {
      opacity: 1;
      transform: scale(1) translateY(0);
    }
  }

  .modal h3 {
    color: hsl(var(--bg-hue), 50%, 85%);
    margin: 0 0 0.5rem 0;
    font-size: 1.5rem;
    font-weight: 500;
  }

  .modal p {
    color: hsl(var(--bg-hue), 30%, 60%);
    margin: 0 0 2rem 0;
  }

  .input-group {
    margin-bottom: 1.5rem;
  }

  .input-group label {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    color: hsl(var(--bg-hue), 50%, 80%);
    margin-bottom: 0.5rem;
    font-weight: 500;
  }

  .input-icon {
    width: 1rem;
    height: 1rem;
  }

  .icon-selector {
    display: grid;
    grid-template-columns: repeat(5, 1fr);
    gap: 0.5rem;
    margin-top: 1rem;
  }

  .icon-option {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.5rem;
    padding: 1rem 0.5rem;
    border: 2px solid rgba(255, 255, 255, 0.1);
    border-radius: 15px;
    background: rgba(255, 255, 255, 0.05);
    color: hsl(var(--bg-hue), 50%, 80%);
    cursor: pointer;
    transition: all 0.3s ease;
    backdrop-filter: blur(10px);
  }

  .icon-option:hover {
    background: rgba(255, 255, 255, 0.1);
    border-color: rgba(255, 255, 255, 0.2);
    transform: translateY(-2px);
  }

  .icon-option.selected {
    background: rgba(99, 102, 241, 0.2);
    border-color: rgba(99, 102, 241, 0.4);
    color: #6366f1;
  }

  .option-icon {
    width: 1.5rem;
    height: 1.5rem;
  }

  .option-label {
    font-size: 0.8rem;
    font-weight: 500;
  }

  .modal-actions {
    display: flex;
    gap: 1rem;
    justify-content: flex-end;
    margin-top: 2rem;
  }

  .btn-primary, .btn-secondary {
    padding: 0.75rem 1.5rem;
    border-radius: 10px;
    border: none;
    cursor: pointer;
    font-weight: 500;
    transition: all 0.3s ease;
  }

  .btn-primary {
    background: linear-gradient(135deg, 
      hsl(var(--bg-hue), 70%, 50%) 0%,
      hsl(var(--bg-hue), 60%, 40%) 100%);
    color: white;
  }

  .btn-primary:disabled {
    opacity: 0.5;
    cursor: not-allowed;
  }

  .btn-secondary {
    background: rgba(255, 255, 255, 0.1);
    color: hsl(var(--bg-hue), 50%, 80%);
    border: 1px solid rgba(255, 255, 255, 0.2);
  }

  /* History Styles */
  .history-interface {
    width: 100%;
    animation: slideInUp 0.6s ease-out;
  }

  .history-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 2rem;
    padding-bottom: 1rem;
    border-bottom: 1px solid rgba(255, 255, 255, 0.1);
  }

  .history-header h2 {
    color: hsl(var(--bg-hue), 50%, 85%);
    margin: 0;
    font-size: 2rem;
    font-weight: 300;
  }

  .back-btn {
    background: rgba(255, 255, 255, 0.1);
    border: 1px solid rgba(255, 255, 255, 0.2);
    border-radius: 10px;
    padding: 0.75rem 1.5rem;
    color: hsl(var(--bg-hue), 50%, 80%);
    cursor: pointer;
    transition: all 0.3s ease;
  }

  .back-btn:hover {
    background: rgba(255, 255, 255, 0.15);
  }

  .export-btn {
    background: linear-gradient(135deg, 
      hsl(var(--bg-hue), 70%, 50%) 0%,
      hsl(var(--bg-hue), 60%, 40%) 100%);
    border: none;
    border-radius: 10px;
    padding: 0.75rem 1.5rem;
    color: white;
    cursor: pointer;
    display: flex;
    align-items: center;
    gap: 0.5rem;
    transition: all 0.3s ease;
  }

  .export-btn:hover {
    transform: translateY(-2px);
    box-shadow: 0 5px 15px rgba(0, 0, 0, 0.3);
  }

  .history-list {
    display: flex;
    flex-direction: column;
    gap: 1rem;
  }

  .history-entry {
    background: rgba(255, 255, 255, 0.05);
    border: 1px solid rgba(255, 255, 255, 0.1);
    border-radius: 15px;
    padding: 1.5rem;
    transition: all 0.3s ease;
  }

  .history-entry:hover {
    background: rgba(255, 255, 255, 0.08);
    transform: translateY(-2px);
  }

  .entry-date {
    font-size: 1.1rem;
    font-weight: 600;
    color: hsl(var(--bg-hue), 50%, 85%);
    margin-bottom: 0.5rem;
  }

  .entry-status {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    margin-bottom: 0.5rem;
  }

  .status-icon.success {
    color: #22c55e;
    width: 1.2rem;
    height: 1.2rem;
  }

  .no-meditation {
    color: hsl(var(--bg-hue), 30%, 50%);
  }

  .session-details {
    display: flex;
    flex-wrap: wrap;
    gap: 1rem;
    margin-top: 0.5rem;
  }

  .session-details .detail-item {
    background: rgba(99, 102, 241, 0.1);
    border: 1px solid rgba(99, 102, 241, 0.2);
    border-radius: 8px;
    padding: 0.5rem 1rem;
  }

  .entry-details {
    display: flex;
    flex-wrap: wrap;
    gap: 1rem;
    margin-top: 0.5rem;
  }

  .detail-item {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    color: hsl(var(--bg-hue), 40%, 70%);
    font-size: 0.9rem;
  }

  .detail-icon {
    width: 1rem;
    height: 1rem;
  }

  .mood-sleep-icon {
    width: 1.2rem;
    height: 1.2rem;
    color: hsl(var(--bg-hue), 60%, 70%);
  }

  .empty-state {
    text-align: center;
    padding: 3rem 2rem;
    color: hsl(var(--bg-hue), 30%, 60%);
  }

  .empty-icon {
    width: 4rem;
    height: 4rem;
    margin: 0 auto 1rem;
    opacity: 0.5;
  }

  .empty-subtitle {
    font-size: 0.9rem;
    margin-top: 0.5rem;
  }

  /* Animations */
  .fade {
    transition: opacity 0.3s ease;
  }

  /* Responsive Design */
  @media (max-width: 768px) {
    .container {
      padding: 1rem;
    }

    .title {
      font-size: 2.5rem;
    }

    .stats {
      flex-direction: row;
      align-items: center;
      gap: 1rem;
    }

    .timer-circle {
      width: 200px;
      height: 200px;
    }

    .timer-number {
      font-size: 4rem;
    }

    .icon-selector {
      grid-template-columns: repeat(3, 1fr);
      gap: 0.3rem;
    }

    .icon-option {
      padding: 0.8rem 0.3rem;
    }

    .option-label {
      font-size: 0.7rem;
    }

    .timer-btn {
      padding: 0.8rem 1.5rem;
      font-size: 1rem;
    }

    .timer-controls {
      flex-direction: column;
      align-items: center;
    }

    .history-header {
      flex-direction: column;
      gap: 1rem;
      align-items: stretch;
    }

    .history-header h2 {
      text-align: center;
    }
  }
</style>
