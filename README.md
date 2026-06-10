<!-- BANNER -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:1a0a14,50:2d1428,100:401e3c&fontColor=f9a8d4&descColor=fb7185&height=220&section=header&text=GlowPilot&fontSize=70&desc=AI%20Virtual%20Dermatology%20Platform&animation=fadeIn" />

<!-- TYPING SVG -->
<div align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&duration=3000&pause=1000&color=F9A8D4&center=true&vCenter=true&width=600&lines=AI-Powered+Skin+Analysis;Virtual+Dermatology+Assistant;Personalized+Skincare+Insights;Not+a+Medical+Diagnosis+%E2%9A%95%EF%B8%8F" alt="Typing SVG" />
  </a>
</div>

<br/>

<!-- BADGES -->
<div align="center">

[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Next.js](https://img.shields.io/badge/Next.js-15-black?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
[![OpenAI](https://img.shields.io/badge/OpenAI-Vision-412991?style=for-the-badge&logo=openai&logoColor=white)](https://openai.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](./LICENSE)

</div>

---

## Overview

**GlowPilot** is an AI-powered virtual dermatology platform that helps users understand their skin health through intelligent image analysis. Upload photos of skin concerns, and the AI assistant provides educational information about potential conditions, skincare recommendations, and guidance on when to seek professional care.

Built with TypeScript and powered by advanced vision-language models, GlowPilot makes preliminary skin health information accessible — while always emphasizing that AI analysis is **not** a substitute for professional dermatological diagnosis.

## Features

### AI Skin Analysis
- Image-based skin condition identification with confidence scoring
- Multi-condition detection from single image uploads
- Comparison tracking over time to monitor changes
- Detailed breakdown of visual characteristics detected

### Intelligent Consultation
- Conversational AI assistant for follow-up questions
- Context-aware responses based on your analysis history
- Skincare routine recommendations tailored to skin type
- Product ingredient analysis and interaction warnings

### Privacy & Security
- All images processed with privacy-first architecture
- No permanent storage of user photos without explicit consent
- End-to-end encryption for data in transit
- User-controlled data deletion

### Health Tracking
- Skin health timeline and progression tracking
- Trigger pattern identification (diet, weather, stress)
- Medication and treatment logging
- Reminders for follow-up checks and dermatologist visits

### Educational Resources
- Condition-specific educational content
- Skincare ingredient database
- UV index integration and sun protection guidance
- Dermatologist directory integration

## Honest Notes

> **Critical information about GlowPilot:**

- **Not a Medical Diagnosis** — GlowPilot provides educational information and AI-generated insights. It is **not** a medical device and does not provide medical diagnoses. Always consult a qualified dermatologist for actual diagnosis and treatment.
- **AI May Misidentify Conditions** — Skin conditions can look similar to both AI and human eyes. The AI may incorrectly identify or miss conditions entirely. A misidentification could delay proper treatment.
- **No Replacement for Professional Care** — This tool is designed to supplement, not replace, professional dermatological care. If you have a concerning skin condition, see a dermatologist.
- **Bias Limitations** — AI models may perform differently across skin tones and types. We continuously work to improve equity but disparities may exist.
- **Emergency Conditions** — If you notice rapidly changing skin lesions, unusual moles, or signs of infection, seek immediate medical attention. Do not wait for AI analysis.

## Quick Start

### Prerequisites
- Node.js 18+
- OpenAI API key (for vision model access)

### Installation

```bash
# Clone the repository

<!-- AUTO-PACKAGE-BADGES:START -->

<!-- AUTO-PACKAGE-BADGES:END -->
git clone https://github.com/mulkymalikuldhrs/GlowPilot.git
cd GlowPilot

# Install dependencies
npm install

# Configure environment
cp .env.example .env
```

### Configuration

Edit `.env`:
```env
OPENAI_API_KEY=your_openai_api_key
NEXT_PUBLIC_APP_URL=http://localhost:3000
DATABASE_URL=your_database_url
```

### Running

```bash
# Development
npm run dev

# Production build
npm run build && npm start
```

Visit `http://localhost:3000` to start using GlowPilot.

## Project Structure

```
GlowPilot/
├── src/
│   ├── app/              # Next.js app router
│   ├── components/       # UI components
│   │   ├── analysis/     # Skin analysis views
│   │   ├── chat/         # AI consultation interface
│   │   └── tracking/     # Health tracking components
│   ├── lib/
│   │   ├── ai/           # AI model integration
│   │   ├── analysis/     # Image processing pipeline
│   │   └── privacy/      # Data privacy utilities
│   └── types/            # TypeScript type definitions
├── public/               # Static assets
└── tests/                # Test suites
```

## Contributing

We welcome contributions, especially in:

1. **Accuracy improvements** — Better prompting, model fine-tuning
2. **Accessibility** — Making the platform usable for all abilities
3. **Skin tone equity** — Helping reduce bias in analysis results
4. **Localization** — Translating the platform for global access

Please fork, create a feature branch, and submit a pull request with a clear description.

## Disclaimer

**GlowPilot is not a medical device and does not provide medical diagnoses.** The AI-generated information is for educational purposes only and should not be used as the basis for medical decisions. Always consult with a qualified healthcare professional or dermatologist for diagnosis and treatment of skin conditions. The authors assume no liability for any health decisions made based on information provided by this platform.

## License

This project is licensed under the **MIT License** — see the [LICENSE](./LICENSE) file for details.

## Author

<div align="center">

**Mulky Malikul Dhaher**

[![GitHub](https://img.shields.io/badge/GitHub-mulkymalikuldhrs-181717?style=flat-square&logo=github)](https://github.com/mulkymalikuldhrs)
[![Email](https://img.shields.io/badge/Email-mulkymalikudhr@mail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:mulkymalikudhr@mail.com)

</div>

---

<!-- FOOTER BANNER -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:1a0a14,50:2d1428,100:401e3c&fontColor=f9a8d4&descColor=fb7185&height=120&section=footer&text=&fontSize=0" />
