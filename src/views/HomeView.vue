<template>
  <div class="home-bg min-h-screen flex flex-col items-center justify-center py-10 px-2">
    <h1 class="home-title mb-10">Bienvenido a SkillBoard</h1>
    <div class="home-card-container">
      <div class="home-card">
        <div class="home-icon skills">
          <svg width="40" height="40" viewBox="0 0 40 40"><circle cx="20" cy="20" r="18" fill="#43cea2"/><text x="20" y="27" text-anchor="middle" font-size="22" font-family="monospace" fill="#fff">🛠️</text></svg>
        </div>
        <div class="home-info">
          <h2 class="home-name">Página de Skills</h2>
          <p class="home-desc">Agrega tus habilidades y asigna su nivel. Edita o elimina cuando quieras.</p>
          <router-link to="/skills" class="home-link">Ir a Skills</router-link>
        </div>
      </div>
      <div class="home-card">
        <div class="home-icon badges">
          <svg width="40" height="40" viewBox="0 0 40 40"><circle cx="20" cy="20" r="18" fill="#f7cac9"/><text x="20" y="27" text-anchor="middle" font-size="22" font-family="monospace" fill="#fff">🏆</text></svg>
        </div>
        <div class="home-info">
          <h2 class="home-name">Página de Badges</h2>
          <p class="home-desc">Desbloquea insignias al alcanzar logros y celebra tu progreso.</p>
          <router-link to="/badges" class="home-link">Ir a Badges</router-link>
        </div>
      </div>
    </div>
    <div class="home-footer">
      <p>SkillBoard te ayuda a visualizar tu crecimiento. ¡Comienza agregando tus habilidades y gana insignias por tu dedicación!</p>
    </div>
  </div>
</template>
<style>
.home-bg {
  background: radial-gradient(circle at 80% 20%, #f7cac9 0%, #43cea2 100%);
  font-family: 'Montserrat', 'Segoe UI', Arial, sans-serif;
}
.home-title {
  font-size: 3rem;
  font-weight: 900;
  color: #22223b;
  text-shadow: 2px 2px 0 #fff, 0 4px 12px #b3b3b3;
  letter-spacing: 2px;
  text-align: center;
}
.home-card-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(340px, 1fr));
  gap: 2.5rem;
  justify-content: center;
  margin-bottom: 2.5rem;
  width: 100%;
  max-width: 900px;
}
.home-card {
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
.home-card:hover {
  transform: translateY(-6px) scale(1.03);
  box-shadow: 0 12px 32px rgba(44, 62, 80, 0.18);
}
.home-icon {
  margin-right: 1.5rem;
  display: flex;
  align-items: center;
  justify-content: center;
}
.home-info {
  flex: 1;
}
.home-name {
  font-size: 1.3rem;
  font-weight: 700;
  color: #22223b;
  margin-bottom: 0.3rem;
}
.home-desc {
  font-size: 1rem;
  color: #4a4e69;
  margin-bottom: 0.7rem;
}
.home-link {
  background: linear-gradient(90deg, #43cea2 0%, #185a9d 100%);
  color: #fff;
  font-weight: 700;
  padding: 0.7rem 2rem;
  border-radius: 1.2rem;
  text-decoration: none;
  box-shadow: 0 2px 8px rgba(44, 62, 80, 0.10);
  transition: background 0.2s, box-shadow 0.2s;
  display: inline-block;
  margin-top: 0.5rem;
}
.home-link:hover {
  background: linear-gradient(90deg, #f7cac9 0%, #43cea2 100%);
  color: #22223b;
  box-shadow: 0 4px 16px rgba(44, 62, 80, 0.18);
}
.home-footer {
  color: #22223b;
  text-align: center;
  font-size: 1.1rem;
  max-width: 600px;
  margin: 0 auto;
  opacity: 0.85;
}
@media (max-width: 700px) {
  .home-card-container {
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }
  .home-card {
    min-width: 90vw;
    max-width: 95vw;
    padding: 1.2rem 1rem;
  }
}
</style>