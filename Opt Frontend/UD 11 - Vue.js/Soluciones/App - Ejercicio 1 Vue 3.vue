<script setup>
// No necesitamos lógica reactiva en este ejercicio,
// pero dejamos preparado el bloque <script setup> del componente.
</script>

<template>
  <!-- Contenedor principal de la aplicación -->
  <div class="contenedor">
    
    <!-- Bloque superior: Título principal y logotipo -->
    <div class="cabecera">
      <img 
        src="./assets/logo.svg" 
        alt="Logotipo oficial de Vue.js" 
        class="logo-vue" 
      />
      <h1>Este es mi primer proyecto Vue.js</h1>
    </div>

    <!-- Bloque inferior: Información histórica -->
    <div class="contenido">
      <h2>Historia y evolución</h2>
      <p>
        Vue.js fue creado por Evan You en 2014 como un framework progresivo centrado en la capa de vista.
      </p>
    </div>

  </div>
</template>

<style scoped>
/* Estilos encapsulados solo para App.vue */
.contenedor {
  max-width: 720px;
  margin: 3rem auto;
  padding: 2rem;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background-color: #ffffff;
  border-radius: 12px;
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.1);
  border-top: 6px solid #42b883; /* Verde oficial de Vue */
}

.cabecera {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  padding-bottom: 1.5rem;
  border-bottom: 1px solid #e2e8f0;
}

.logo-vue {
  width: 90px;
  height: 90px;
  margin-bottom: 1rem;
}

h1 {
  color: #35495e; /* Azul oscuro oficial de Vue */
  font-size: 1.9rem;
  margin: 0;
}

.contenido {
  margin-top: 1.5rem;
  line-height: 1.6;
}

h2 {
  color: #42b883;
  font-size: 1.4rem;
  margin-bottom: 0.5rem;
}

p {
  color: #334155;
  font-size: 1.05rem;
  margin: 0;
}
</style>