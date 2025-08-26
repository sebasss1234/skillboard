<template>
  <div class="badges-bg min-h-screen flex flex-col items-center justify-center py-10 px-2">
    <h1 class="badges-title mb-10">Tus Insignias</h1>
    <div class="badges-card-container">
      <div class="badges-card">
        <div class="badges-icon gold">
          <svg width="48" height="48" viewBox="0 0 48 48" fill="none"><circle cx="24" cy="24" r="20" fill="#FFD700" stroke="#B8860B" stroke-width="4"/><text x="24" y="30" text-anchor="middle" font-size="22" font-family="monospace" fill="#B8860B">★</text></svg>
        </div>
        <div class="badges-info">
          <h3 class="badges-name">Bien Equilibrado</h3>
          <p class="badges-desc">Promedio ≥ 3.5</p>
          <span class="badges-status locked">Bloqueado</span>
        </div>
      </div>
      <div class="badges-card">
        <div class="badges-icon silver">
          <svg width="48" height="48" viewBox="0 0 48 48" fill="none"><circle cx="24" cy="24" r="20" fill="#C0C0C0" stroke="#808080" stroke-width="4"/><text x="24" y="30" text-anchor="middle" font-size="22" font-family="monospace" fill="#808080">✪</text></svg>
        </div>
        <div class="badges-info">
          <h3 class="badges-name">Maestro</h3>
          <p class="badges-desc">Promedio ≥ 4.5</p>
          <span class="badges-status locked">Bloqueado</span>
        </div>
      </div>
      <div class="badges-card">
        <div class="badges-icon bronze">
          <svg width="48" height="48" viewBox="0 0 48 48" fill="none"><circle cx="24" cy="24" r="20" fill="#CD7F32" stroke="#8B5C2A" stroke-width="4"/><text x="24" y="30" text-anchor="middle" font-size="22" font-family="monospace" fill="#8B5C2A">♛</text></svg>
        </div>
        <div class="badges-info">
          <h3 class="badges-name">Constante</h3>
          <p class="badges-desc">5 habilidades nivel 5</p>
          <span class="badges-status locked">Bloqueado</span>
        </div>
      </div>
    </div>
    <div class="badges-nav">
      <router-link to="/skills" class="badges-link">Ir a Skills</router-link>
      <router-link to="/" class="badges-link">Inicio</router-link>
    </div>
  </div>
</template>

<style>
.badges-bg {
  background: radial-gradient(circle at 20% 40%, #f7cac9 0%, #92a8d1 100%);
  font-family: 'Montserrat', 'Segoe UI', Arial, sans-serif;
}
.badges-title {
  font-size: 3rem;
  font-weight: 900;
  color: #22223b;
  text-shadow: 2px 2px 0 #fff, 0 4px 12px #b3b3b3;
  letter-spacing: 2px;
  text-align: center;
}
.badges-card-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: 2.5rem;
  justify-content: center;
  margin-bottom: 2.5rem;
  width: 100%;
  max-width: 1100px;
}
.badges-card {
  background: linear-gradient(120deg, #fff 60%, #f7cac9 100%);
  border-radius: 2rem;
  box-shadow: 0 6px 24px rgba(44, 62, 80, 0.12);
  display: flex;
  align-items: center;
  padding: 2rem 2.5rem;
  min-width: 280px;
  max-width: 340px;
  transition: transform 0.2s, box-shadow 0.2s;
  border: 2px solid #e2e8f0;
}
.badges-card:hover {
  transform: translateY(-6px) scale(1.03);
  box-shadow: 0 12px 32px rgba(44, 62, 80, 0.18);
}
.badges-icon {
  margin-right: 1.5rem;
  display: flex;
  align-items: center;
  justify-content: center;
}
.badges-info {
  flex: 1;
}
.badges-name {
  font-size: 1.3rem;
  font-weight: 700;
  color: #22223b;
  margin-bottom: 0.3rem;
}
.badges-desc {
  font-size: 1rem;
  color: #4a4e69;
  margin-bottom: 0.7rem;
}
.badges-status {
  display: inline-block;
  padding: 0.3rem 1rem;
  border-radius: 1rem;
  font-size: 0.9rem;
  font-weight: 600;
  background: #e2e8f0;
  color: #a0aec0;
  margin-top: 0.2rem;
}
.badges-status.locked {
  background: repeating-linear-gradient(135deg, #e2e8f0, #e2e8f0 10px, #f7cac9 10px, #f7cac9 20px);
  color: #b3b3b3;
}
.badges-icon.gold svg {
  filter: drop-shadow(0 0 6px #FFD700);
}
.badges-icon.silver svg {
  filter: drop-shadow(0 0 6px #C0C0C0);
}
.badges-icon.bronze svg {
  filter: drop-shadow(0 0 6px #CD7F32);
}
.badges-nav {
  display: flex;
  gap: 1.5rem;
  justify-content: center;
  margin-top: 1.5rem;
}
.badges-link {
  background: linear-gradient(90deg, #43cea2 0%, #185a9d 100%);
  color: #fff;
  font-weight: 700;
  padding: 0.7rem 2rem;
  border-radius: 1.2rem;
  text-decoration: none;
  box-shadow: 0 2px 8px rgba(44, 62, 80, 0.10);
  transition: background 0.2s, box-shadow 0.2s;
}
.badges-link:hover {
  background: linear-gradient(90deg, #f7cac9 0%, #92a8d1 100%);
  color: #22223b;
  box-shadow: 0 4px 16px rgba(44, 62, 80, 0.18);
}
@media (max-width: 700px) {
  .badges-card-container {
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }
  .badges-card {
    min-width: 90vw;
    max-width: 95vw;
    padding: 1.2rem 1rem;
  }
}
</style>
