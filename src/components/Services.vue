
<script setup>

// QUESTION: Where are my images stored?
// Inside the assets folder.

// QUESTION: How do I access images stored inside src/assets?
// Import them into my component.

import familyLaw from '../assets/family-law.jpg'
import businessLaw from '../assets/business-law.jpg'
import estatePlanning from '../assets/estate-planning.jpg'

// QUESTION: Am I displaying multiple services?
// Yes, therefore I need an array of objects.

const services = [
  {
    id: 1,
    title: 'Family Law',
    description:
      'Compassionate guidance through divorce, child custody, and family matters.',

    // QUESTION: Which imported image belongs to this service?
    image: familyLaw
  },
  {
    id: 2,
    title: 'Business Law',
    description:
      'Protect your business interests with practical and strategic legal guidance.',

    // Reference the imported business law image.
    image: businessLaw
  },
  {
    id: 3,
    title: 'Estate Planning',
    description:
      'Protect your loved ones, preserve your legacy, and plan for the future.',

    // Reference the imported estate planning image.
    image: estatePlanning
  }
]

</script>

<template>

  <!-- QUESTION: What contains this entire section? -->
  <!-- The ID allows the navigation to locate this section. -->

  <section id="services" class="services">

    <!-- QUESTION: How do I control the overall content width? -->

    <div class="services-container">

      <!-- QUESTION: How do I group my introductory text? -->

      <div class="section-header">

        <!-- Small introductory heading. -->

        <p class="section-subtitle">
          How We Can Help
        </p>

        <!-- Main section heading. -->

        <h2>Areas of Practice</h2>

        <!-- Supporting description. -->

        <p class="section-description">
          Personalized legal support for every
          stage of your life.
        </p>

      </div>

      <!-- QUESTION: What container will arrange my cards? -->

      <div class="service-grid">

        <!-- QUESTION: How do I create a card for each service? -->
        <!-- Use v-for to iterate through the services array. -->

        <article
          v-for="service in services"
          :key="service.id"
          class="service-card"
        >

          <!-- QUESTION: Which image should this card display? -->
          <!-- Bind the src attribute to the current service. -->

          <img
            :src="service.image"
            :alt="service.title"
            class="card-image"
          />

          <!-- QUESTION: How do I group the card's text elements? -->

          <div class="card-content">

            <!-- Display the current service's title. -->

            <h3>{{ service.title }}</h3>

            <!-- Display the current service's description. -->

            <p>{{ service.description }}</p>

            <!-- Direct visitors to the future contact section. -->

            <a href="#contact" class="card-link">
              Learn More →
            </a>

          </div>

        </article>

      </div>

    </div>

  </section>

</template>

<style scoped>

/* QUESTION: How should my entire section look? */

.services {
  /* Maintain our original cream background. */
  background-color: #faf8f3;

  /* 90px top/bottom and 6% left/right. */
  padding: 90px 6%;
}

/* QUESTION: How do I prevent the content from becoming too wide? */

.services-container {
  max-width: 1200px;

  /* Center the container horizontally. */
  margin: 0 auto;
}

/* QUESTION: How do I position the introductory text? */

.section-header {
  text-align: center;

  /* Create space between the heading and cards. */
  margin-bottom: 45px;
}

/* QUESTION: How should my small subtitle look? */

.section-subtitle {
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 3px;
  text-transform: uppercase;
  color: #627861;
  margin: 0 0 15px;
}

/* QUESTION: How do I style my main heading? */

.section-header h2 {
  font-family: Georgia, serif;
  font-size: clamp(32px, 4vw, 48px);
  font-weight: 400;
  color: #263d30;
  margin: 0 0 18px;
}

/* QUESTION: How should my supporting paragraph look? */

.section-description {
  font-size: 16px;
  line-height: 1.7;
  color: #68736a;
  margin: 0;
}

/* QUESTION: How do I arrange three cards side by side? */

.service-grid {
  display: grid;

  /* Create three equally sized columns. */
  grid-template-columns: repeat(3, minmax(0, 1fr));

  /* Create space between the cards. */
  gap: 28px;
}

/* QUESTION: How should each individual card look? */

.service-card {
  background-color: white;
  border: 1px solid #e1e5dd;
  border-radius: 12px;

  /* Keep images inside the rounded corners. */
  overflow: hidden;

  /* Stack the image and content vertically. */
  display: flex;
  flex-direction: column;

  /* Give the card a subtle shadow. */
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.04);

  /* Smoothly animate the hover effect. */
  transition: transform 0.3s ease,
              box-shadow 0.3s ease;
}

/* QUESTION: What happens when I hover over a card? */

.service-card:hover {
  /* Move the card upward by six pixels. */
  transform: translateY(-6px);

  /* Increase the shadow. */
  box-shadow: 0 12px 30px rgba(0, 0, 0, 0.08);
}

/* QUESTION: How do I give every image the same dimensions? */

.card-image {
  width: 100%;
  height: 240px;

  /* Fill the image area without distortion. */
  object-fit: cover;

  /* Keep the center of the image visible. */
  object-position: center;

  display: block;
}

/* QUESTION: How do I position the elements inside my card? */

.card-content {
  /* Create space inside the card. */
  padding: 28px;

  /* Activate Flexbox. */
  display: flex;

  /* Stack the heading, paragraph and link vertically. */
  flex-direction: column;

  /* Occupy the remaining space inside the card. */
  flex: 1;
}

/* QUESTION: How should each card heading look? */

.card-content h3 {
  font-family: Georgia, serif;
  font-size: 25px;
  font-weight: 400;
  color: #263d30;
  margin: 0 0 15px;
}

/* QUESTION: How do I make the paragraph readable? */

.card-content p {
  font-size: 15px;
  line-height: 1.8;
  color: #68736a;
  margin: 0 0 25px;
}

/* QUESTION: How should the Learn More link look? */

.card-link {
  color: #344e3d;
  font-size: 14px;
  font-weight: 600;
  text-decoration: none;

  /* Push the link to the bottom of the card. */
  margin-top: auto;

  /* Keep the link aligned to the left. */
  align-self: flex-start;
}

/* QUESTION: What happens when I hover over the link? */

.card-link:hover {
  text-decoration: underline;
}

/* QUESTION: How should the cards appear on tablets? */

@media (max-width: 1024px) {
  .service-grid {
    /* Switch to two columns. */
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

/* QUESTION: How should the cards appear on mobile phones? */

@media (max-width: 768px) {
  .service-grid {
    /* Switch to one column. */
    grid-template-columns: 1fr;
  }

  .services {
    padding: 60px 6%;
  }
}

</style>
