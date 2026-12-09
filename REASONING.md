# REASONING.md — Court of Moravia

Dec 9, 2026 · @Kevin

Why the visual language of Court of Moravia looks the way it does. Companion to DESIGN.md (what the rules are); this document records why they exist.

## 1. Why

**The signal.** A reader who arrives with a problem should take away: "they understand, they know this too, and they know what they are doing", or "they know what they do, they will surely help us".

**What would put them off:**

- Gibberish and jargon.
- A visual that is unreadable in the sense of not knowing where to file it (not illegible).
- Looking like everybody else.

**Trust is the key.** The identity should look neither like slop nor like a scam. Half-thought design and copy can turn capable people away at the door.

**The visual language follows from this.** The reader is under pressure from silos, noise and confusion (see section 2), so the system aims for calm, order and clarity, with a human side that keeps it from being cold.

## 2. For whom

**Primary reader:** a person outside CoM who meets the visual for the first time, most often in a sales deck, on LinkedIn or on a business card. The main output is the sales deck; next come LinkedIn headers, PDFs for clients and NFC cards, and almost everything runs online (about 99%).

**Who that person usually is:** someone inside a company, medium to large by Czech standards, often in a senior role. Most often (honestly) someone from Jezevec's network, which is meant to change. Typically middle to upper management who needs a change because something in the company does not work: silos, communication noise, confusion in processes, confusion in the flow of power.

**What they should grasp in the first seconds:** a precise, craft-minded subject with a human side, not another tech company.

## 3. How

Three words decide what belongs in the system and what does not: **function, sense, space.**

- **Function** is measurable: an element either fulfils a function or it does not. Fluff fulfils an atmospheric function, but that alone could excuse any amount of fluff or chrome, which is why sense is named next.
- **Sense:** it has to make sense, either overall or within the rules. "It makes sense that for this goal this element is here and like this."
- **Space** is first whitespace, and second the way elements reach into it. They either define it or balance it.

## 4. Colour

Red stays as the single accent because it is CoM's legacy colour, and the brand has been tied to it for about 20 years.

- **Context:** the March 2025 call framed the move from the corsair identity to the guild identity as leaving red behind. The corsair identity was mainly red with turquoise as a supplement.
- **Alternative tried:** a teal-led scheme that inverted the corsair palette, as the guild identity was first expected to have. It was dropped quickly because it did not make sense.
- **Why red holds:** it is a real asset of the company, and its perceived effect (aggression, speed, passion, raised pulse) is widely believed. The belief matters, not the psychology behind it.
- **Known cost:** `#DF1717` gives 3.8:1 on `--color-black`, so it is limited to large text and UI. See the usage rule in DESIGN.md.

**First colour and identity drafts:** the first palette drafts showed a colour clash, and it became clear quickly that they were not right. Some elements were kept, others were not reached yet.

- **Old versus new palette:** teal, red, graphite and warm white became red, lighter teal, warm grey and a near-black field that dominates.
- **Draft system:** primary black, grey, teal and red plus four secondary hues, tied to six constellations and six dice, each in its own colour.
- **Fonts:** Geist Sans and Geist Mono were colour-coded as teal and red in the typography draft.

**What the drafts became:**

- **Colour meanings were a demo.** The hues were assigned to constellations and dice without much thought, only to show how the system could work.
- **The palette itself continues, as one colour per project.** CoM itself is purely red. The project Rozhraní is entirely teal instead of red. Gilda, as a sub-project, is blue. The remaining hues wait on the bench.
- **Constellations and dice:** only the filled dice are used, and constellations and the other dice variants are not. A few fluff elements are in use.
- **Micrographics:** an interesting trend a year or two ago, but expensive to maintain. That may change with LLMs.

**Colour ownership:** project colours never mix.

- **Why:** each project has its own audience, and the owner of the sandbox decides the colour.
- **CoM on a Rozhraní site:** the CoM element takes the host's colour, teal. In practice it is white, because white is the colour intended for a dark background.
- **Rozhraní on a CoM site:** the Rozhraní element is red.

**Source of truth:** the current DESIGN.md is written mainly for CoM, which acts as the pilot (a first swallow). The vision is one markdown that governs all CoM outputs and sub-projects.

- **Option A:** a tokenised `--color-accent` and an extended palette inside DESIGN.md.
- **Option B:** a separate set of rules for each project.
- **Stated direction:** one source of truth for every CoM output, which points to option A.

**Colour model:** the palette moves to OKLCH, and absolute colour consistency is dropped as a goal.

- **Original vision:** palette hues would differ only in saturation, to keep absolute colour consistency.
- **Why it failed:** this cannot be achieved in HSB, HSL or RGB.
- **Step:** rewrite the colours in OKLCH, where some consistency is achievable.
- **Decision:** decouple the idea of absolute colour consistency. It serves nothing and makes the situation harder.

**OKLCH anchor:** a contrast floor, not the lightness of red.

- **Direction:** the palette is anchored by a contrast floor and each colour picks its own lightness within it. Red's lightness is not the anchor.
- **Open problem:** the sub-project colours are not settled. Rozhraní's `#9ef2fa` cuts the eyes as too bright, and Gilda's `#196fe6` is too dark. The fix is not decided.
- **Red idea, not decided:** red could become `#c31a24`, which would be acceptable on both white and black. The current red stays `#DF1717` until then.

**Backgrounds and palette requirement:** the palette is dark-only for now.

- **Light mode:** a white or light mode will probably never exist. If it does, a separate palette is defined for it.
- **Dark palettes:** the hues should have similar, close OKLCH lightness and chroma values.
- **Key requirement:** the palette must let the lightest and a dark shade of one colour sit on each other, as in the ANSI invert hover. That hover still has to be optimised.

**Invert pair:** a helper value, optimised for black and dark backgrounds.

- **Intent:** foreground red on a darker red background, using a colour that already meets AA or even AAA contrast.
- **Optimised for:** black and dark backgrounds.
- **Status of the light value:** a helper value only. It does not stand on its own anywhere, at most in error messages, and only after consideration.

## 5. Typography

Geist Mono for headings and short text, Geist for body text. The pair won fairly clearly.

- **Reasoning chain:** guilds were craft groups, and craft always carried technique and technology, even when the output was artistic. CoM is projected as a guild of builders and architects, so the aesthetics of technical drawings suggested themselves.
- **Why monospace:** it simply looks technical. It reads badly in longer text for everyone who is not a programmer, so it is kept to headings and short text, and Geist carries the body.
- **Medieval guild in the 21st century:** this frame was also on the table, but little of it has carried over so far. That belongs to the Gilda project, not to mainline CoM. A 21st-century guild would probably include programmers and coders, so a technical aesthetic might be close to them. Guild halls and documents were nearly always carefully decorated.
- **Serifs not tried:** the moodboard decided clearly, and serifs made little sense. The corsair identity used IM Fell, which is serif cosplay par excellence.

**Hero heading in Geist, not Mono:** the hero is the first heading anyone sees. CoM is precise but still human, and the hero is the place to show that. A monospace greeting would put CoM in a position it does not want to be in.

**Tone shift after the hero:** the hero heading is a welcome, in the sense of "hi, we are people too". From the next section on, the tone turns to process, precision, technique and craft, which is why those headings are in Geist Mono. This has not been examined in depth, and it probably does not have the proportion to deserve it.

**Capitals:** headings and buttons are set in capitals for the technical aesthetic and for contrast with the body text.

- **Never in:** body text and links. Body text should not shout.
- **Where they belong:** headings and buttons. A heading can afford it because it is meant to pull attention.

**Capitals: limits and defence.** Non-heading capital elements (nav, labels, numerals) use a wider range of sizes, and there are never many of them on one page; where there are, they sit together. Quantity does not turn capitals into mere tone. Grouped capitals also help legibility.

**Czech diacritics.** Capitals with diacritics (Č, Ř, Ů, Ě) need room, but headings run with tighter leading by design, so this is accepted as is.

**Weight: Light as the default.** Regular looked too heavy in its drawing for something called regular, so Light is the base weight. ExtraLight is most likely a relic of earlier iterations: ExtraLight = Light, and ExtraLight is no longer used.

## 6. Geometry and space

**8px scale.** 8 divides cleanly in an emergency and has elegant multiples, so no half pixel ever appears. Compared with 5/10 or 6/12, an 8px gap is clearly noticeable without being too large.

**1px strokes.** 1px is thin enough not to disturb and still visible. 2px was tried briefly: heavier lines made the whole identity feel less serious and less balanced, more childish and off-balance.

**Stroke limits.** 1px is the optimum. 2px is borderline tolerable. Anything above 2px is wrong.

**Pill vs square buttons (a hot debate, an experiment).** Position: all interactive elements on a page should share one colour and be clearly distinguishable. In a square-cornered identity, a single round object does that playfully. It also matches the mainstream UI paradigm that clickable means round.

The counterpoint: square buttons work too. They were used until now (including in the builders) and only need to be handled with skill.

Status: pills are an experiment, a hypothesis being tested, not a settled rule.

**How the pill hypothesis is checked:** first the feeling of stakeholders, second A/B testing.

**What is measured:** CTA clicks, Hotjar tracking, hesitation to click and time to click, and overall orientation on the page.

**Corner marks and frames.**

- **Corner marks are D&D dice (D4 to D20).** They stand for the game, playfulness and the LARP roots of CoM.
- **Barcodes are Morse code** spelling COM and COURT OF MORAVIA.
- **PDF417 and Aztec codes carry the designer's name.** It is a funny easter egg and may or may not change.
- **The corners are a small nod to printers' trim marks.** They belong to the fluff layer. Printers had guilds too, and like them CoM is going through a rapid technological change. The corners mark out the play area.
- **The edges are not marked.** There would be too many lines everywhere: visual overload.

**Boxes: SBOX, VERBOX, HORBOX.**

- **SBOX** is for short content that asks a question and answers it straight away.
- **VERBOX** offers a topic and a number of points under it.
- **HORBOX** is the same as VERBOX, laid out horizontally.

The split is a relic of decks and Figma, where vertical and horizontal gaps need different rules so the content fits. In theory the three can merge into one component that carries both rule sets and can be switched. It would then be responsive and spare the pain of making mobile versions of content.

## 7. Atmosphere

**The shader.** The background shader shows a D12 die in motion, another easter egg. Because it is blurred, it gives the identity a certain organic quality that still has a physical order to it.

**Why it exists.** The identity ran without it until now and was flat, a little boring and too technical. The new landing is more interesting because something moves and changes slowly, but not so much that it pulls attention where it should not.

**Direction.** The plan is to have all the dice as shaders and to use them as backgrounds for posts and websites.

**Rule: the shader fades once the page scrolls.** Technically, after scrolling the shader dims to near black (heroMix 0). This is the technical form of "do not pull attention where it should not go".

**Where restraint ends.** Motion would start to disturb if the die drifted arbitrarily from side to side, or if it moved or rotated even about 20% faster.

**What was deliberately left out: a dot grid.** It would be too much. Dots are a nice background element, but once they are scattered loosely and nothing aligns to them, they act as fluff, not as a grid. On a full-screen element that is an expensive indulgence.

**Fluff needs its own logic.** A grid cannot be put in the background with nothing aligned to it. For that reason fluff is for now used only in the corners and in the bars.

**The noise layer.**

- **Function:** it reduces banding and helps the shader dissolve organically into the page.
- **Idea:** it adds a certain entropy to a clean blur. This extends the thesis of precise versus human: it is not really a duality, and the boundaries are blurred.
- **Note:** the second point is an ex post explanation, not the original reason.

## 8. References and tension

**The core tension: precise vs human.** It runs through the hero in Geist, the shader and the noise layer. The boundary between the two is blurred rather than a duality.

- **Most precise:** the top bar and bottom bar. They are rulers, especially when a long barcode sits in them.
- **Most human:** probably the shader and Geist, though this is not certain.
- **Reconciled:** typography, mono against proportional.
- **Not reconciled (possibly):** pill buttons. Mono means square, but border-radius means round. Where else the two sides do not meet is not known.

**References.** The strongest influences:

- **Functional graphics:** typically automotive industry design such as markings on windows, and industrial design in general.
- **Architectural drawings.**
- **Infographics and information signs:** print work and machining.
- **The old CoM identity.**

**What was taken on purpose:** a focus on function and cleanliness.

**From the old CoM identity:** illustrations, however nice, are an expensive asset. So when assets are used, they should be modular at most: a set of simple things can build the complexity too, without creating all of it from scratch every time.

**What was rejected: the first-glance digital look.** Terminal, TUI and CLI aesthetics, and things like "///" as a divider between elements. It did not make sense even at first, and at some point a boundary had to be drawn, because that is simply not CoM. CoM is not tech-adjacent.

**Known tension.** This sits uneasily with the "medieval guild in the 21st century" frame, which would plausibly have programmers and computers. It is accepted as is: a tension, left open.

## 9. Anti-patterns

- Light mode as the primary mode.
- "///" used as decoration.
- Senseless fluff elements.
- Not using the created dice, but hallucinated ones instead.
- A serious intervention in the colour palette.
- Playing at terminal or TUI.
- Simulating CRT effects.
- Nonsensical grids, there for effect and not for function.
- Neobrutalist non-blur box drop shadows on buttons.
- Overdone micro-delight moments.
- Overdone animation.
- Stroke enlarged above 2px.

**How the rules are meant to be used.** Following DESIGN.md, there are hardly any ways to go wrong, because the rules are built to hold up in different contexts and needs. The vision is not to define everything first and treat detours as offences. It is to define the basic rules and then note how to improve outputs that are suboptimal. Typical issues are not enough whitespace, too much text, and combining elements that do not belong together.

## 10. Decision log

Compiled from the sections above. Status: settled, experiment, or open.

**Settled**

- Red `#DF1717` is the single accent for CoM (legacy colour, about 20 years); a teal inversion was tried and dropped.
- One colour per project; the owner of the site decides the colour; colours never mix.
- Dark-only; a light mode, if it ever exists, gets its own palette.
- Geist Mono for headings from h2, UI and numerals; Geist for the hero and body text.
- Capitals in headings and buttons, never in body text or links.
- Light is the base weight; ExtraLight is a relic and no longer used.
- 8px scale; 1px strokes, 2px borderline tolerable, nothing above.
- Corner marks (dice, Morse barcodes, trim-mark nod) instead of marked edges.
- Shader (D12 in motion) with a noise layer; it fades once the page scrolls.
- Rejected: terminal, TUI, CRT and "///" aesthetics.

**Experiment**

- Pill buttons as the default, checked by stakeholder feeling first and A/B testing second (CTA clicks, Hotjar, hesitation and time to click, orientation).

**Open**

- Move the palette to OKLCH anchored by a contrast floor; the teal `#9ef2fa` is too bright and the blue `#196fe6` too dark; the red `#c31a24` idea is undecided.
- A helper light value for the invert pair (foreground red on a darker red), never standalone, at most in error messages.
- One source of truth: `--color-accent` plus an extended palette, or a separate rule set per project.
- Merge SBOX, VERBOX and HORBOX into one switchable component.
- All dice as shaders for post and web backgrounds.
- Ornament and micrographics may return with LLMs.
