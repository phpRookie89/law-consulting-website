<script setup>
// QUESTION: What information introduces the law firm?

const hero = {
  // What is the introductory message?
  subtitle: "Personalized Legal Guidance",

  // What is the main headline?
  title: "Protect What Matters Most.",

  // How does the firm help its clients?
  description:
    "Navigate life's legal challenges with clarity, confidence, and compassionate representation. We're here to protect your rights and help you move forward.",

  // Which photograph should I display?
  image: "/images/attorney.jpg",

  // What action should visitors take?
  buttonText: "Schedule a Consultation",
};
</script>

<template>
  <!-- What section am I building? -->
  <section id="home" class="hero">
    <!-- How do I darken the background image? -->
    <div class="hero-overlay"></div>

    <!-- Where will I place my text and button? -->
    <div class="hero-content">
      <!-- What is my main heading? -->
      <h1>{{ hero.title }}</h1>

      <!-- What supporting information should appear? -->
      <p>{{ hero.description }}</p>

      <!-- Where should the user go when they click? -->
      <a href="#contact" class="hero-button"> {{ hero.buttonText }} → </a>
    </div>
  </section>
</template>

<style scoped>
/* How should the entire hero section look? */
.hero {
  position: relative;
  width: 100%;
  min-height: 650px;

  /* What image should cover the background? */
  background-image: url("../assets/hero3.jpg");
  background-size: cover;
  background-position: 50% 36%;
  background-repeat: no-repeat;

  /* How do I position the content on the right? */
  display: flex;
  justify-content: flex-end;

  /* How do I center the content vertically? */
  align-items: center;

  /* How much space should surround the content? */
  padding: 60px 8%;
  box-sizing: border-box;
}

/* How do I make white text easier to read? */
.hero-overlay {
  position: absolute;
  inset: 0;
  background: rgba(0, 0, 0, 0.2);
}

/* How should the text container behave? */
.hero-content {
  position: relative;
  z-index: 1;
  width: 45%;
  color: white;
}

/* How should the main heading look? */
.hero-content h1 {
  font-family: Georgia, serif;
  font-size: clamp(42px, 5vw, 76px);
  font-style: italic;
  font-weight: 400;
  line-height: 1.05;
  margin: 0 0 20px;
}

/* How should the description look? */
.hero-content p {
  font-size: 18px;
  line-height: 1.6;
  margin-bottom: 30px;
}

.hero-button {
  display: inline-block;

  /* What background color should my button have? */
  background-color: var(--accent-color);

  /* What color should my button text be? */
  color: var(--primary-color);

  /* Remove the default underline. */
  text-decoration: none;

  /* Create space inside the button. */
  padding: 17px 25px;

  /* Slightly round the corners. */
  border-radius: 5px;

  font-size: 14px;

  /* Smoothly transition between colors. */
  transition: background-color 0.3s ease;
}

/* What happens when someone hovers over the button? */
.hero-button:hover {
  background-color: var(--accent-dark);
  color: var(--white);
}

/* What happens when someone uses a mobile device? */
@media (max-width: 768px) {
  .hero {
    min-height: 600px;
    justify-content: center;
    align-items: flex-end;
    padding: 40px 25px;
  }

  .hero-content {
    width: 100%;
  }

  .hero-content h1 {
    font-size: 44px;
  }

  .hero-overlay {
    background: rgba(0, 0, 0, 0.4);
  }
}
</style>
