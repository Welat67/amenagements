import { useState } from "react";
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { motion } from "framer-motion";
import { Phone, Mail, Hammer, Fence, Trees, Home, X, ChevronLeft, ChevronRight } from "lucide-react";

export default function WelatAmenagement() {
  const [lightboxOpen, setLightboxOpen] = useState(false);
  const [lightboxImage, setLightboxImage] = useState("");
  const [lightboxIndex, setLightboxIndex] = useState(0);

  // Formulaire devis
  const [formData, setFormData] = useState({
    name: "",
    email: "",
    phone: "",
    service: "",
    message: "",
    file: null,
  });

  const handleChange = (e) => {
    const { name, value, files } = e.target;
    setFormData({ ...formData, [name]: files ? files[0] : value });
  };

  const handleSubmit = async (e) => {
    e.preventDefault();

    // 🔐 Envoi via Gmail (Google Apps Script côté serveur)
    // 1) Déployez le script (fourni dans le chat) en tant que Web App et copiez l'URL dans GMAIL_WEBAPP_URL
    const GMAIL_WEBAPP_URL = "https://script.google.com/macros/s/REPLACE_WITH_YOUR_DEPLOYMENT_ID/exec"; // <-- à remplacer

    // Si un fichier est joint, on le convertit en base64 pour l'envoyer proprement au script
    const fileToBase64 = (file) =>
      new Promise((resolve, reject) => {
        if (!file) return resolve(null);
        const reader = new FileReader();
        reader.onload = () => resolve(reader.result);
        reader.onerror = (err) => reject(err);
        reader.readAsDataURL(file); // data:*/*;base64,XXXX
      });

    try {
      const fileB64 = await fileToBase64(formData.file);

      const payload = {
        name: formData.name,
        email: formData.email,
        phone: formData.phone,
        service: formData.service,
        message: formData.message,
        fileName: formData.file?.name || null,
        fileB64, // peut être null si pas de fichier
        to: "welatamenagements@gmail.com", // destinataire principal (vous)
      };

      const res = await fetch(GMAIL_WEBAPP_URL, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(payload),
      });

      const data = await res.json();
      if (!res.ok || data.status !== "ok") throw new Error(data.error || "Send failed");

      alert("Votre demande de devis a bien été envoyée ! Vous allez recevoir un email de confirmation.");
      setFormData({ name: "", email: "", phone: "", service: "", message: "", file: null });
    } catch (err) {
      console.error(err);
      alert("Erreur lors de l'envoi par Gmail. Vérifiez la configuration du Web App et réessayez.");
    }
  };

  // Générer un tableau de 40 images
  const galleryImages = Array.from({ length: 40 }, (_, i) => `/images/photo${i + 1}.jpg`);

  // Générer un tableau de 60 images pour la galerie mosaïque
  const mosaicImages = Array.from({ length: 60 }, (_, i) => `/images/mosaic${i + 1}.jpg`);

  const allImages = [...galleryImages, ...mosaicImages];

  const openLightbox = (src) => {
    const index = allImages.indexOf(src);
    setLightboxIndex(index);
    setLightboxImage(src);
    setLightboxOpen(true);
  };

  const closeLightbox = () => {
    setLightboxOpen(false);
    setLightboxImage("");
  };

  const showPrev = () => {
    const newIndex = (lightboxIndex - 1 + allImages.length) % allImages.length;
    setLightboxIndex(newIndex);
    setLightboxImage(allImages[newIndex]);
  };

  const showNext = () => {
    const newIndex = (lightboxIndex + 1) % allImages.length;
    setLightboxIndex(newIndex);
    setLightboxImage(allImages[newIndex]);
  };

  return (
    <div className="min-h-screen bg-gray-50 text-gray-800">
      {/* Header */}
      <header className="bg-green-700 text-white p-6 shadow-lg">
        <div className="max-w-6xl mx-auto flex justify-between items-center">
          <h1 className="text-2xl font-bold">Welat Aménagements Extérieurs</h1>
          <Button className="bg-white text-green-700 font-semibold rounded-2xl shadow-md">
            Demander un devis gratuit
          </Button>
        </div>
      </header>

      {/* Hero Section */}
      <section
        className="relative bg-cover bg-center h-[60vh] flex items-center justify-center"
        style={{ backgroundImage: "url('/images/hero.jpg')" }}
      >
        <div className="bg-black bg-opacity-50 p-6 rounded-2xl text-center">
          <h2 className="text-4xl md:text-5xl font-bold text-white mb-4">
            Embellissez vos extérieurs
          </h2>
          <p className="text-lg text-gray-200 mb-6">
            Pavage • Clôtures • Réseaux • Aménagement paysager • Maçonnerie
          </p>
          <Button className="bg-green-600 text-white font-semibold px-6 py-3 rounded-2xl shadow-lg">
            Voir nos réalisations
          </Button>
        </div>
      </section>

      {/* Services */}
      <section className="py-16 max-w-6xl mx-auto px-6">
        <h3 className="text-3xl font-bold text-center mb-10">Nos Services</h3>
        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-5 gap-8">
          <Card className="rounded-2xl shadow-md">
            <CardContent className="p-6 text-center">
              <Hammer className="mx-auto mb-4 w-10 h-10 text-green-700" />
              <h4 className="text-xl font-semibold mb-2">Pose de réseau</h4>
              <p>Installation et raccordement de réseaux extérieurs.</p>
            </CardContent>
          </Card>

          <Card className="rounded-2xl shadow-md">
            <CardContent className="p-6 text-center">
              <Home className="mx-auto mb-4 w-10 h-10 text-green-700" />
              <h4 className="text-xl font-semibold mb-2">Pavage</h4>
              <p>Création d’allées, terrasses et sols esthétiques.</p>
            </CardContent>
          </Card>

          <Card className="rounded-2xl shadow-md">
            <CardContent className="p-6 text-center">
              <Fence className="mx-auto mb-4 w-10 h-10 text-green-700" />
              <h4 className="text-xl font-semibold mb-2">Clôtures</h4>
              <p>Installation de clôtures modernes et durables.</p>
            </CardContent>
          </Card>

          <Card className="rounded-2xl shadow-md">
            <CardContent className="p-6 text-center">
              <Trees className="mx-auto mb-4 w-10 h-10 text-green-700" />
              <h4 className="text-xl font-semibold mb-2">Aménagement paysager</h4>
              <p>Conception et réalisation de vos espaces verts.</p>
            </CardContent>
          </Card>

          <Card className="rounded-2xl shadow-md">
            <CardContent className="p-6 text-center">
              <Hammer className="mx-auto mb-4 w-10 h-10 text-green-700" />
              <h4 className="text-xl font-semibold mb-2">Maçonnerie</h4>
              <p>Travaux de maçonnerie et aménagement en dur.</p>
            </CardContent>
          </Card>
        </div>
      </section>

      {/* Galerie 40 photos */}
      <section className="py-16 bg-gray-100">
        <div className="max-w-6xl mx-auto px-6">
          <h3 className="text-3xl font-bold text-center mb-10">Galerie de Réalisations</h3>
          <div className="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6">
            {galleryImages.map((src, index) => (
              <motion.img
                key={index}
                whileHover={{ scale: 1.05 }}
                className="rounded-2xl shadow-md object-cover w-full h-64 cursor-pointer"
                src={src}
                alt={`Réalisation ${index + 1}`}
                onClick={() => openLightbox(src)}
              />
            ))}
          </div>
        </div>
      </section>

      {/* Galerie mosaïque */}
      <section className="py-16 bg-white">
        <div className="max-w-7xl mx-auto px-6">
          <h3 className="text-3xl font-bold text-center mb-10">Galerie Complète</h3>
          <div className="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-6 gap-4">
            {mosaicImages.map((src, index) => (
              <motion.img
                key={index}
                whileHover={{ scale: 1.05 }}
                className="rounded-xl shadow-sm object-cover w-full h-40 cursor-pointer"
                src={src}
                alt={`Mosaïque ${index + 1}`}
                onClick={() => openLightbox(src)}
              />
            ))}
          </div>
        </div>
      </section>

      {/* Formulaire de devis */}
      <section className="py-16 bg-gray-100">
        <div className="max-w-4xl mx-auto px-6">
          <h3 className="text-3xl font-bold text-center mb-10">Demander un devis en ligne</h3>
          <form onSubmit={handleSubmit} className="grid grid-cols-1 gap-6">
            {/* Astuce RGPD et info confirmation */}
            <p className="text-sm text-gray-600">En envoyant ce formulaire, vous recevrez un <strong>email de confirmation</strong> à l'adresse indiquée.</p>
            <input
              type="text"
              name="name"
              placeholder="Votre nom"
              value={formData.name}
              onChange={handleChange}
              className="p-3 border rounded-xl"
              required
            />
            <input
              type="email"
              name="email"
              placeholder="Votre email"
              value={formData.email}
              onChange={handleChange}
              className="p-3 border rounded-xl"
              required
            />
            <input
              type="tel"
              name="phone"
              placeholder="Votre téléphone"
              value={formData.phone}
              onChange={handleChange}
              className="p-3 border rounded-xl"
              required
            />
            <select
              name="service"
              value={formData.service}
              onChange={handleChange}
              className="p-3 border rounded-xl"
              required
            >
              <option value="">Sélectionnez un service</option>
              <option value="pavage">Pavage</option>
              <option value="clotures">Clôtures</option>
              <option value="paysager">Aménagement paysager</option>
              <option value="reseaux">Pose de réseau</option>
              <option value="maconnerie">Maçonnerie</option>
            </select>
            <textarea
              name="message"
              placeholder="Décrivez votre projet"
              value={formData.message}
              onChange={handleChange}
              className="p-3 border rounded-xl"
              rows="5"
              required
            ></textarea>
            <input
              type="file"
              name="file"
              onChange={handleChange}
              className="p-3 border rounded-xl"
            />
            <Button type="submit" className="bg-green-700 text-white px-6 py-3 rounded-2xl shadow-lg">
              Envoyer ma demande
            </Button>
          </form>
        </div>
      </section>

      {/* Lightbox */}
      {lightboxOpen && (
        <div className="fixed inset-0 bg-black bg-opacity-80 flex items-center justify-center z-50">
          <button
            className="absolute top-6 right-6 text-white text-3xl"
            onClick={closeLightbox}
          >
            <X />
          </button>
          <button
            className="absolute left-6 text-white text-4xl"
            onClick={showPrev}
          >
            <ChevronLeft />
          </button>
          <img src={lightboxImage} alt="Agrandie" className="max-h-[90%] max-w-[90%] rounded-2xl shadow-lg" />
          <button
            className="absolute right-6 text-white text-4xl"
            onClick={showNext}
          >
            <ChevronRight />
          </button>
        </div>
      )}

      {/* Contact */}
      <section className="py-16 max-w-6xl mx-auto px-6">
        <h3 className="text-3xl font-bold text-center mb-10">Contactez-nous</h3>
        <div className="flex flex-col md:flex-row justify-between items-center gap-8">
          <div className="text-center md:text-left">
            <p className="flex items-center justify-center md:justify-start mb-4">
              <Phone className="mr-2 text-green-700" /> 06 00 00 00 00
            </p>
            <p className="flex items-center justify-center md:justify-start">
              <Mail className="mr-2 text-green-700" /> welatamenagements@gmail.com
            </p>
          </div>
          <Button className="bg-green-700 text-white px-6 py-3 rounded-2xl shadow-lg">
            Demander un devis gratuit
          </Button>
        </div>
      </section>

      {/* Footer */}
      <footer className="bg-green-700 text-white p-6 text-center">
        <p>© {new Date().getFullYear()} Welat Aménagements Extérieurs - Tous droits réservés</p>
      </footer>
    </div>
  );
}
