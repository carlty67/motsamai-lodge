# Motsamai Guest Lodge — Website Template

A complete, responsive, performance-focused website template for **Motsamai Guest Lodge**, Malindela, Bulawayo — *Home of the Traveller*.

Built with **React 19 · Vite · Tailwind CSS 4 · React Router · Lucide React**. No animation libraries, no UI kits, no CMS.


Project structure

```
motsamai-guest-lodge/
├─ index.html                 SEO defaults, structured data
├─ package.json
├─ vite.config.js
├─ public/
│  ├─ favicon.svg  robots.txt  sitemap.xml  _redirects
│  └─ images/placeholders/    generated placeholder images
├─ scripts/
│  └─ generate-placeholders.mjs   (optional) regenerates placeholders
└─ src/
   ├─ main.jsx  App.jsx  index.css      entry, routes, theme tokens
   ├─ data/                  ← ALL EDITABLE CONTENT
   │  site · navigation · home · pages · images · rooms · facilities
   │  dining · conferences · gallery · testimonials
   ├─ pages/                 Home, Accommodation, Dining, Conferences,
   │                         Gallery, About, Contact, NotFound
   ├─ components/
   │  ├─ layout/             Header, Footer, Layout, ScrollManager, FloatingWhatsApp
   │  ├─ sections/           Hero, Introduction, AccommodationPreview, Facilities,
   │  │                      DiningSection, ConferencesSection, GalleryPreview,
   │  │                      Testimonials, LocationContact, ContactDetails, ClosingCta
   │  ├─ rooms/              RoomCard, RoomRow, AmenityList
   │  ├─ gallery/            Gallery (masonry), Lightbox
   │  ├─ forms/              BookingEnquiryForm, ContactForm, EnquiryPanel, TextField, FormSuccess
   │  └─ ui/                 Button, Container, Section, SectionHeading, Img, Logo,
   │                         Reveal, PageHero, MapEmbed, DraftBadge, BrandIcons
   ├─ hooks/                 useScrolled, usePageMeta
   └─ lib/                   icons, content, whatsapp, submit
```

 Research notes

Address and the general nature of the lodge (guest accommodation in Malindela, Bulawayo) come from public travel listings; those listings were **not** treated as verified for facilities, prices or room types, so none are stated as fact in the template. Please verify everything with the lodge.
