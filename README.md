import { motion } from "framer-motion";
import { Button } from "@/components/ui/button";
import { Card, CardContent } from "@/components/ui/card";
import { Globe, Sparkles, Cpu, Layers, Mail } from "lucide-react";

export default function TheCreativeCheckLuxury() {
  return (
    <div className="min-h-screen bg-gradient-to-br from-black via-[#0A0A0F] to-black text-white font-light">

      {/* NAVBAR */}
      <header className="fixed top-0 w-full z-50 backdrop-blur-xl bg-black/40 border-b border-white/10">
        <div className="max-w-7xl mx-auto flex justify-between items-center px-10 py-6">
          <span className="tracking-[0.4em] uppercase text-sm">The Creative Check</span>
          <nav className="hidden md:flex gap-10 text-xs uppercase tracking-widest text-neutral-400">
            <a href="#vision" className="hover:text-white">Vision</a>
            <a href="#services" className="hover:text-white">Services</a>
            <a href="#work" className="hover:text-white">Work</a>
            <a href="#contact" className="hover:text-white">Contact</a>
          </nav>
        </div>
      </header>

      {/* HERO */}
      <section className="min-h-screen flex items-center justify-center text-center px-8">
        <motion.div
          initial={{ opacity: 0, scale: 0.95 }}
          animate={{ opacity: 1, scale: 1 }}
          transition={{ duration: 1.2 }}
          className="max-w-6xl"
        >
          <h1 className="text-6xl md:text-7xl xl:text-8xl font-extralight leading-tight">
            Designing the Future
            <br />
            <span className="italic text-neutral-400">of Premium Brands</span>
          </h1>
          <p className="mt-10 max-w-3xl mx-auto text-lg text-neutral-400">
            A hi-tech creative agency delivering luxury digital experiences for global brands,
            innovators, and visionaries.
          </p>
          <div className="mt-14 flex justify-center gap-6">
            <Button className="rounded-full px-12 py-7 tracking-widest uppercase text-sm">
              Start a Project
            </Button>
            <Button variant="outline" className="rounded-full px-12 py-7 tracking-widest uppercase text-sm border-white/20">
              Explore Work
            </Button>
          </div>
        </motion.div>
      </section>

      {/* VISION */}
      <section id="vision" className="py-32 px-10 max-w-6xl mx-auto text-center">
        <Globe className="mx-auto mb-6 text-neutral-500" />
        <h2 className="text-4xl font-extralight tracking-wider mb-8">Global Vision</h2>
        <p className="text-neutral-400 leading-loose text-lg">
          We work across borders and cultures, blending technology, creativity, and strategy
          to build brands that feel intelligent, timeless, and unmistakably premium.
        </p>
      </section>

      {/* SERVICES */}
      <section id="services" className="py-32 px-10 bg-black/60">
        <h2 className="text-center text-4xl font-extralight tracking-wider mb-20">What We Do</h2>
        <div className="grid md:grid-cols-4 gap-10 max-w-7xl mx-auto">
          {[{
            icon: Sparkles,
            title: "Luxury Branding",
            desc: "Identity systems crafted with precision and restraint."
          },{
            icon: Cpu,
            title: "Hi-Tech Experiences",
            desc: "Web, motion, and interactive systems powered by modern tech."
          },{
            icon: Layers,
            title: "Creative Systems",
            desc: "Scalable design languages for global consistency."
          },{
            icon: Globe,
            title: "Global Strategy",
            desc: "Positioning brands for international markets."
          }].map((s, i) => (
            <Card key={i} className="bg-white/5 border border-white/10 rounded-3xl">
              <CardContent className="p-10">
                <s.icon className="h-10 w-10 mb-6 text-neutral-300" />
                <h3 className="text-lg tracking-wide mb-3">{s.title}</h3>
                <p className="text-sm text-neutral-400 leading-relaxed">{s.desc}</p>
              </CardContent>
            </Card>
          ))}
        </div>
      </section>

      {/* WORK */}
      <section id="work" className="py-32 px-10 max-w-7xl mx-auto">
        <h2 className="text-center text-4xl font-extralight tracking-wider mb-20">Selected Work</h2>
        <div className="grid md:grid-cols-3 gap-10">
          {["Global Brand Identity", "Luxury SaaS Platform", "Cinematic Web Experience"].map((item, i) => (
            <Card key={i} className="bg-white/5 border border-white/10 rounded-3xl">
              <CardContent className="p-20 text-center text-neutral-400 tracking-wide">
                {item}
              </CardContent>
            </Card>
          ))}
        </div>
      </section>

      {/* CONTACT */}
      <section id="contact" className="py-40 px-10 text-center">
        <h2 className="text-4xl font-extralight tracking-wider mb-10">Let’s Build the Exceptional</h2>
        <p className="text-neutral-400 max-w-2xl mx-auto mb-14 text-lg">
          If you’re building something ambitious, we’re ready to elevate it.
        </p>
        <Button className="rounded-full px-16 py-8 tracking-widest uppercase text-sm inline-flex gap-3">
          <Mail className="h-4 w-4" /> Contact the Studio
        </Button>
      </section>

      {/* FOOTER */}
      <footer className="border-t border-white/10 py-10 text-center text-xs tracking-widest uppercase text-neutral-500">
        © {new Date().getFullYear()} The Creative Check · Global Hi-Tech Creative Studio
      </footer>
    </div>
  );
}
