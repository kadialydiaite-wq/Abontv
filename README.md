# Abontv
Pour regarder des film
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>AbonTV - Abonnements Netflix & Prime</title>
  <style>
    body { margin: 0; font-family: Arial, sans-serif; background-color: #f5f5f5; color: #333; }
    header { background: #fff; padding: 20px; display: flex; justify-content: space-between; align-items: center; border-bottom: 1px solid #ddd; }
    .logo { font-size: 24px; font-weight: bold; color: #000; }
    .logo span { color: #e64a19; }
    nav a { margin: 0 15px; text-decoration: none; color: #333; font-weight: bold; }
    .hero { background: #0d1b2a; color: #fff; padding: 80px 20px; text-align: center; }
    .hero h1 { font-size: 36px; margin-bottom: 10px; }
    .hero p { font-size: 18px; margin-bottom: 30px; }
    .cta-btn { background: #e64a19; color: #fff; padding: 12px 25px; font-size: 16px; border: none; border-radius: 5px; cursor: pointer; text-decoration: none; }
    .section { padding: 40px 20px; background: #fff; text-align: center; }
    .section h2 { margin-bottom: 20px; }
    .section p, .section a { margin: 5px 0; font-size: 16px; }
    .testimonials { padding: 40px 20px; background: #fff; text-align: center; }
    .testimonial { display: inline-block; width: 280px; margin: 15px; background: #f9f9f9; padding: 20px; border-radius: 8px; box-shadow: 0 2px 4px rgba(0,0,0,0.1); }
    .stars { color: #fbc02d; margin-top: 10px; }
    .offers-table { width: 100%; max-width: 600px; margin: 0 auto 40px; border-collapse: collapse; }
    .offers-table th, .offers-table td { border: 1px solid #ddd; padding: 10px; }
    .offers-table th { background-color: #eee; }
    .offers-table td:last-child a { background: #e64a19; color: #fff; padding: 6px 12px; border-radius: 4px; text-decoration: none; }
    footer { background: #0d1b2a; color: #fff; padding: 20px; text-align: center; }
    .whatsapp { background: #25d366; color: #fff; padding: 10px 20px; border-radius: 30px; text-decoration: none; display: inline-block; margin-top: 20px; }
    @media (max-width: 600px) {
      .testimonial, .offers-table { width: 100%; }
      nav { flex-direction: column; align-items: center; }
    }
  </style>
</head>
<body>
  <header>
    <div class="logo"><span>&#9658;</span> AbonTV</div>
    <nav>
      <a href="#offres">Offres</a>
      <a href="#paiement">Paiement</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <section class="hero">
    <h1>Abonne-toi à Netflix & Prime en 1 clic</h1>
    <p>rapide, simple, sécurisé</p>
    <a class="cta-btn" href="#offres">Voir les Offres</a>
  </section>

  <section id="offres" class="section">
    <h2>Nos Offres</h2>
    <table class="offers-table">
      <thead>
        <tr>
          <th>Abonnement</th>
          <th>Durée</th>
          <th>Prix</th>
          <th>Action</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>Netflix 1 écran</td>
          <td>1 mois</td>
          <td>2500 F</td>
          <td><a href="#paiement">Acheter</a></td>
        </tr>
        <tr>
          <td>Netflix 4 écrans</td>
          <td>1 mois</td>
          <td>4000 F</td>
          <td><a href="#paiement">Acheter</a></td>
        </tr>
        <tr>
          <td>Amazon Prime Video</td>
          <td>1 mois</td>
          <td>2000 F</td>
          <td><a href="#paiement">Acheter</a></td>
        </tr>
      </tbody>
    </table>
  </section>

  <section class="testimonials">
    <h2>Témoignages</h2>
    <div class="testimonial">
      <p>"Service rapide et fiable. Merci !"</p>
      <div class="stars">★★★★★</div>
      <strong>Jean D.</strong>
    </div>
    <div class="testimonial">
      <p>"J’ai reçu mon abonnement en 5 min."</p>
      <div class="stars">★★★★★</div>
      <strong>Marie B.</strong>
    </div>
    <div class="testimonial">
      <p>"Très professionnel, je recommande."</p>
      <div class="stars">★★★★★</div>
      <strong>Sophie L.</strong>
    </div>
  </section>

  <section id="paiement" class="section">
    <h2>Paiement</h2>
    <p><strong>Orange Money :</strong> 77 522 90 08</p>
    <p><strong>Wave :</strong> 76 722 22 76</p>
    <p>Envoyez la preuve de paiement par WhatsApp ou Email après l’envoi.</p>
  </section>

  <section id="contact" class="section">
    <h2>Contact</h2>
    <p><strong>WhatsApp :</strong> <a href="https://wa.me/221767222276">76 722 22 76</a></p>
    <p><strong>Email :</strong> <a href="mailto:kadialydiaite@gmail.com">kadialydiaite@gmail.com</a></p>
  </section>

  <footer>
    <p>&copy; 2025 AbonTV - Tous droits réservés</p>
    <a class="whatsapp" href="https://wa.me/221767222276">Contact WhatsApp</a>
  </footer>
</body>
</html>
