<template>
  <div class="skills-bg min-h-screen flex flex-col items-center py-10 px-2">
    <h1 class="skills-title mb-10">Tus Habilidades</h1>
    <div class="skills-form-card">
      <div class="skills-icon">
        <svg width="40" height="40" viewBox="0 0 40 40"><circle cx="20" cy="20" r="18" fill="#43cea2"/><text x="20" y="27" text-anchor="middle" font-size="22" font-family="monospace" fill="#fff">🛠️</text></svg>
      </div>
      <div class="skills-form-info">
        <h2 class="skills-form-title">Agregar habilidad</h2>
        <p class="skills-form-desc">Escribe una habilidad y selecciona su nivel (1-5). Puedes editar o eliminar después.</p>
        <form class="skills-form flex flex-col md:flex-row gap-4 mb-4 items-center justify-center">
          <input type="text" placeholder="Ejemplo: CSS, Vue.js, etc." class="skills-input" disabled />
          <select class="skills-select" disabled>
            <option>Nivel 1</option>
            <option>Nivel 2</option>
            <option>Nivel 3</option>
            <option>Nivel 4</option>
            <option>Nivel 5</option>
          </select>
          <button type="button" class="skills-btn" disabled>Agregar</button>
        </form>
      </div>
    </div>
    <div class="skills-history-card">
      <div class="skills-icon">
        <svg width="40" height="40" viewBox="0 0 40 40"><circle cx="20" cy="20" r="18" fill="#f7cac9"/><text x="20" y="27" text-anchor="middle" font-size="22" font-family="monospace" fill="#fff">📋</text></svg>
      </div>
      <div class="skills-history-info">
        <h2 class="skills-history-title">Historial de habilidades</h2>
        <p class="skills-history-desc">Visualiza y edita tus habilidades. Cambia el nivel o elimina si lo necesitas.</p>
        <ul class="skills-list">
          <li class="skills-list-item">
            <span class="skills-list-name">Skill Example</span>
            <div class="skills-list-actions">
              <span class="skills-list-label">Nivel:</span>
              <select class="skills-list-select" disabled>
                <option>1</option>
                <option>2</option>
                <option>3</option>
                <option>4</option>
                <option>5</option>
              </select>
              <button type="button" class="skills-list-remove" disabled>Eliminar</button>
            </div>
          </li>
          <li class="skills-list-item">
            <span class="skills-list-name">Another Skill</span>
            <div class="skills-list-actions">
              <span class="skills-list-label">Nivel:</span>
              <select class="skills-list-select" disabled>
                <option>1</option>
                <option>2</option>
                <option>3</option>
                <option>4</option>
                <option>5</option>
              </select>
              <button type="button" class="skills-list-remove" disabled>Eliminar</button>
            </div>
          </li>
        </ul>
      </div>
    </div>
    <div class="skills-nav">
      <router-link to="/badges" class="skills-link">Ver Badges</router-link>
      <router-link to="/" class="skills-link">Inicio</router-link>
    </div>
  </div>
</template>
<style>
.skills-bg {
  background: radial-gradient(circle at 80% 20%, #f7cac9 0%, #43cea2 100%);
  font-family: 'Montserrat', 'Segoe UI', Arial, sans-serif;
}
.skills-title {
  font-size: 3rem;
  font-weight: 900;
  color: #22223b;
  text-shadow: 2px 2px 0 #fff, 0 4px 12px #b3b3b3;
  letter-spacing: 2px;
  text-align: center;
}
.skills-form-card, .skills-history-card {
  background: linear-gradient(120deg, #fff 60%, #f7cac9 100%);
  border-radius: 2rem;
  box-shadow: 0 6px 24px rgba(44, 62, 80, 0.12);
  display: flex;
  align-items: center;
  padding: 2rem 2.5rem;
  min-width: 280px;
  max-width: 700px;
  margin-bottom: 2.5rem;
  border: 2px solid #e2e8f0;
}
.skills-icon {
  margin-right: 1.5rem;
  display: flex;
  align-items: center;
  justify-content: center;
}
.skills-form-info, .skills-history-info {
  flex: 1;
}
.skills-form-title, .skills-history-title {
  font-size: 1.5rem;
  font-weight: 700;
  color: #22223b;
  margin-bottom: 0.3rem;
}
.skills-form-desc, .skills-history-desc {
  font-size: 1rem;
  color: #4a4e69;
  margin-bottom: 0.7rem;
}
.skills-form {
  margin-top: 1rem;
}
.skills-input, .skills-select {
  border-radius: 1rem;
  border: 1px solid #e2e8f0;
  padding: 0.7rem 1.2rem;
  font-size: 1rem;
  background: #f7f7f7;
  color: #22223b;
  outline: none;
}
.skills-btn {
  background: linear-gradient(90deg, #43cea2 0%, #185a9d 100%);
  color: #fff;
  font-weight: 700;
  padding: 0.7rem 2rem;
  border-radius: 1.2rem;
  border: none;
  box-shadow: 0 2px 8px rgba(44, 62, 80, 0.10);
  transition: background 0.2s, box-shadow 0.2s;
}
.skills-btn:hover {
  background: linear-gradient(90deg, #f7cac9 0%, #43cea2 100%);
  color: #22223b;
  box-shadow: 0 4px 16px rgba(44, 62, 80, 0.18);
}
.skills-list {
  list-style: none;
  padding: 0;
  margin: 0;
}
.skills-list-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: #f7f7f7;
  border-radius: 1rem;
  padding: 1rem 1.5rem;
  margin-bottom: 1rem;
  box-shadow: 0 2px 8px rgba(44, 62, 80, 0.08);
}
.skills-list-name {
  font-weight: 600;
  color: #22223b;
}
.skills-list-actions {
  display: flex;
  align-items: center;
  gap: 0.7rem;
}
.skills-list-label {
  font-size: 0.95rem;
  color: #4a4e69;
}
.skills-list-select {
  border-radius: 1rem;
  border: 1px solid #e2e8f0;
  padding: 0.3rem 1rem;
  font-size: 1rem;
  background: #fff;
  color: #22223b;
  outline: none;
}
.skills-list-remove {
  background: none;
  color: #e63946;
  font-weight: 700;
  border: none;
  cursor: pointer;
  text-decoration: underline;
  font-size: 1rem;
  margin-left: 0.5rem;
}
.skills-nav {
  display: flex;
  gap: 1.5rem;
  justify-content: center;
  margin-top: 1.5rem;
}
.skills-link {
  background: linear-gradient(90deg, #43cea2 0%, #185a9d 100%);
  color: #fff;
  font-weight: 700;
  padding: 0.7rem 2rem;
  border-radius: 1.2rem;
  text-decoration: none;
  box-shadow: 0 2px 8px rgba(44, 62, 80, 0.10);
  transition: background 0.2s, box-shadow 0.2s;
}
.skills-link:hover {
  background: linear-gradient(90deg, #f7cac9 0%, #43cea2 100%);
  color: #22223b;
  box-shadow: 0 4px 16px rgba(44, 62, 80, 0.18);
}
@media (max-width: 700px) {
  .skills-form-card, .skills-history-card {
    min-width: 90vw;
    max-width: 95vw;
    padding: 1.2rem 1rem;
  }
}
</style>
