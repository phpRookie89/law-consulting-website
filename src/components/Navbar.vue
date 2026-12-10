
<script setup>

// QUESTION: What information do I need for my navigation?
// ANSWER: An array containing all my navigation links.

// QUESTION: Which sections should my law website have?

const navLinks = [
  { id: 1, name: 'Home', href: '#home' },
  { id: 2, name: 'Practice Areas', href: '#services' },
  { id: 3, name: 'About', href: '#about' },
  { id: 4, name: 'Contact', href: '#contact' }
]

</script>

<template>

  <!-- QUESTION: What element should contain my navigation? -->
  <!-- ANSWER: A semantic nav element. -->

  <nav class="navbar">

    <!-- QUESTION: How do I group the navigation content? -->

    <div class="nav-container">

      <!-- QUESTION: Where should my business name appear? -->

      <!-- QUESTION: What is the name of the business? -->

<a href="#home" class="logo">
  Wilkinson & Associates.
  <span>Attorneys at Law</span>
</a>

      <!-- QUESTION: How do I group my navigation links? -->

      <ul class="nav-links">

        <!-- QUESTION: How do I loop through my array? -->
        <!-- ANSWER: Use Vue's v-for directive. -->

        <li
          v-for="link in navLinks"
          :key="link.id"
        >

          <!-- QUESTION: Where should each link take the user? -->
          <!-- ANSWER: Bind href to the object's href property. -->

          <a :href="link.href">

            <!-- QUESTION: What text should I display? -->

            {{ link.name }}

          </a>

        </li>

      </ul>

    <!-- QUESTION: What action should potential clients take? -->

<a href="#contact" class="booking-button">
  Schedule a Consultation
</a>

    </div>

  </nav>

</template>


<style scoped>

/* QUESTION: What background should my navbar have? */

.navbar {
  background-color: var(--white);
  padding: 22px 6%;
  border-bottom: 1px solid var(--border-color);
}

/* QUESTION: How do I arrange the navigation horizontally? */

.nav-container {
  display: flex;
  align-items: center;
  justify-content: space-between;
  max-width: 1400px;
  margin: 0 auto;
  gap: 25px;
}

/* QUESTION: How should my business name appear? */

.logo {
  font-family: Georgia, serif;
  font-size: 28px;
  font-weight: bold;

  /* Retrieve our global navy blue color. */
  color: var(--primary-color);

  text-decoration: none;
}

/* QUESTION: How should my business subtitle appear? */

.logo span {
  display: block;
  font-family: Arial, sans-serif;
  font-size: 10px;
  font-weight: normal;
  letter-spacing: 2px;
  text-transform: uppercase;
  margin-top: 5px;

  /* Apply our dark gold accent. */
  color: var(--accent-dark);
}

/* QUESTION: How do I arrange my navigation links? */

.nav-links {
  display: flex;
  align-items: center;
  gap: 30px;
  list-style: none;
  padding: 0;
  margin: 0;
}

/* QUESTION: How should the navigation links look? */

.nav-links a {
  color: var(--primary-color);
  text-decoration: none;
  font-size: 15px;
  font-weight: 500;
  transition: color 0.3s ease;
}

/* QUESTION: What happens when someone hovers over a link? */

.nav-links a:hover {
  color: var(--accent-dark);
}

/* QUESTION: How should my consultation button look? */

.booking-button {
  background-color: var(--primary-color);
  color: var(--white);
  padding: 13px 22px;
  border-radius: 5px;
  text-decoration: none;
  font-size: 14px;
  transition: background-color 0.3s ease;
}

/* QUESTION: How should the button respond to hovering? */

.booking-button:hover {
  background-color: var(--accent-dark);
}

/* QUESTION: How should my navigation appear on mobile? */

@media (max-width: 768px) {
  .nav-container {
    flex-direction: column;
    gap: 20px;
  }

  .nav-links {
    flex-wrap: wrap;
    justify-content: center;
    gap: 20px;
  }

  .logo {
    text-align: center;
  }
}

</style>
