# Larynx Lab

A browser-based 3D model of the larynx for teaching laryngeal anatomy and movement in voice pedagogy, made by Chadley Ballantyne, Stetson University. Companion to the Vowel Synth Lab, the Phonation Lab, and the other MUSC 364 labs.

![Demo of the Larynx Lab](demo.gif)

*Demo: pitch rising in side view as the cricothyroid tilts the cartilages, then naming the thyroid, double-clicking it to see through, and naming the vocal folds. No sound in the GIF.*

## Demo videos

Short clips recorded from the lab itself. All have the lab's own sound except "Tapping parts and labels."

- [Pitch rising](demos/pitch.mp4): side view, C3 to C4 in M1; the cricothyroid tilts the cartilages and the folds stretch.
- [M1 to M2](demos/m1-to-m2.mp4): D4 in M1, then M2, then back; the fold slice shows the folds thinning and the vibration changing.
- [Adduction pad](demos/adduction-pad.mp4): from breathy up to pressed, then across to falsetto, with the fold slice.
- [Stress curves](demos/stress-curves.mp4): C3 to D4 in M1, then M2; the marker slides along the layer stress curves (after Titze 2017).
- [From above, with the pad](demos/from-above-with-pad.mp4): the glottis from open for breathing through breathy, balanced, and pressed, then across to M2.
- [Tapping parts and labels](demos/tapping-parts-and-labels.mp4): the phone layout; tap parts for their cards, double-tap to see through, turn on all labels, and turn the model (no sound).
- [Male and female larynx](demos/male-to-female-larynx.mp4): from above, G3 in M1 on the male larynx, then the female larynx; the model gets smaller, the thyroid angle opens, the folds get shorter and thinner, and the pitch goes up an octave. Then back, and to the female larynx again.

- 3D cartilages (thyroid, cricoid, arytenoids, epiglottis), the hyoid bone, the intrinsic muscles (CT, TA, LCA, IA, PCA), the vocal folds and vocal ligament, and the cricothyroid and cricoarytenoid joints
- Tap any part, or pick it from the Parts list, to see its name, what it does, and what it is doing right now
- Views: front, side, back, from above (front at the top, as in a laryngoscope view), and 3/4; drag to turn, scroll or pinch to zoom
- Pitch: the model finds how far the folds must stretch for the note, using the string equation and the layer stress curves from Titze (2017, Fig. 5), then tilts the thyroid on the cricoid to get that length. In M1 the TA carries the tension at low notes and the folds stay short; in M2 the ligament and cover must be stretched for the same note. Higher up, the ligament takes over in both
- Tension graph: stress against stretch for the cover, ligament, and TA, with the folds' current stretch marked
- Fold shape and vibration after Zhang (2016) and Yoshinaga and Zhang (2025): TA bulges the lower edge in and thickens the vibrating surface (about 2.5 to 5.1 mm); a thicker surface gives a larger vertical phase difference and a longer closed phase; thin folds don't close fully
- Adduction and register on the Herbst and Švec pad: TA (membranous medialization) left to right, cartilaginous adduction (PCA opening, LCA and IA closing) bottom to top
- Fold slice (coronal) showing vibrating thickness and the vertical phase difference, slowed down
- Sound: the Vowel Synth Lab's closure pulse through five resonances. Firmer closure and more TA make a narrower, stronger pulse; a gap at the back adds breath noise
- Two larynges: the Male larynx and Female larynx buttons switch the anatomy (typical adult sizes by sex, not voice type or gender identity; a countertenor sings treble with a male larynx). The pitch range and vowel resonances follow the button: male E2 to E5, female D3 to D6 (Titze 2000, Table 7.3). The female model is smaller (about 72% front to back and 71% in height, after Titze 2000, Fig. 7.2, and Abitbol 2019, p. 44), has a more open thyroid angle and no thyroid prominence, a 10 mm membranous fold against 16 mm (Titze 2000, Fig. 7.6), and folds two-thirds as thick (2 mm against 3 mm, after Zhang 2021). Following Zhang (2021), fold length mainly sets pitch and loudness, thickness mainly sets the closed quotient and spectral slope, and shorter folds close more completely. Above C5 in M1 on the female larynx, a note points out Titze's estimated chest ceiling for a 10 mm fold (2000, pp. 300-301)

The shapes are simplified from standard adult male and female anatomy for teaching, not measurement. The female width (about 90% of the male, worked out from Abitbol's circumference figures), the more open thyroid angle it produces, and how much of the female fold thinning lowers the closed quotient are teaching estimates. The links between the controls, the muscles, fold shape, and sound are rules drawn from the sources below, not a physical simulation of vibration (the Phonation Lab is the physics model).

References (full list with what each is used for is at the bottom of the page):

- Abitbol J (2019). The Female Voice. Plural Publishing. (Chapter 3: female larynx dimensions and shape.)
- Alipour-Haghighi F, Titze IR (1985). Viscoelastic modeling of canine vocalis muscle in relaxation. JASA 78(6):1939-1943. https://doi.org/10.1121/1.392701
- Alipour-Haghighi F, Titze IR (1991). Elastic models of vocal fold tissues. JASA 90(3):1326-1331. https://doi.org/10.1121/1.401924
- Herbst CT, Qiu Q, Schutte HK, Švec JG (2011). Membranous and cartilaginous vocal fold adduction in singing. JASA 129(4):2253-2262. https://doi.org/10.1121/1.3552874
- Herbst CT, Švec JG (2014). Adjustment of glottal configurations in singing. Journal of Singing 70(3):301-308. (The adduction and register pad is drawn after its Fig. 4, turned upside down.)
- Herbst CT, Ternström S, Švec JG (2009). Investigation of four distinct glottal configurations in classical singing: a pilot study. JASA 125(3):EL104-EL109. https://doi.org/10.1121/1.3057860
- Min YB, Titze IR, Alipour-Haghighi F (1995). Stress-strain response of the human vocal ligament. Ann Otol Rhinol Laryngol 104(7):563-569. https://doi.org/10.1177/000348949510400711
- Titze IR (2000). Principles of Voice Production (2nd printing). National Center for Voice and Speech. (Chapters 7 to 10: male and female larynx size, fold lengths, singing ranges, the C5 chest ceiling.)
- Titze IR (2017). Human speech: a restricted use of the mammalian larynx. J Voice 31(2):135-141. https://doi.org/10.1016/j.jvoice.2016.06.003
- Titze IR, Luschei ES, Hirano M (1989). Role of the thyroarytenoid muscle in regulation of fundamental frequency. J Voice 3(3):213-224. https://doi.org/10.1016/S0892-1997(89)80003-7
- Yoshinaga T, Zhang Z (2025). Thyroarytenoid muscle fiber orientation regulates the ability to modulate vocal fold vertical thickness. PLoS ONE 20(12):e0337735. https://doi.org/10.1371/journal.pone.0337735
- Zhang Z (2016). Mechanics of human voice production and control. JASA 140(4):2614-2635. https://doi.org/10.1121/1.4964509
- Zhang Z (2021). Contribution of laryngeal size to differences between male and female voice production. JASA 150(6):4511-4521. https://doi.org/10.1121/10.0009033

The 3D shapes are original, modeled in code from standard laryngeal anatomy. Rendering by three.js (MIT License).

## License

© 2026 Chadley Ballantyne. Free and open source under the [GNU General Public License v3](LICENSE). You may use, share, and adapt this lab. Any version you share must keep the visible credit (© 2026 Chadley Ballantyne · ChadleyBallantyne.com, with a link to the original) and stay under the same license. See [NOTICE.md](NOTICE.md) for the full terms. Built with Claude.
