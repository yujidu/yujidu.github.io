---
title: Fresh concrete thixotropy paper accepted in Cement and Concrete Composites
date: '2026-12-05'
image: /images/news/2026-12-fresh-concrete.jpg
label: Cement and Concrete Composites
image_fit: cover
headline: 'An elasto-viscoplastic thixotropic model for fresh concrete capturing flow-rest transition'
summary: Our solid-like, thixotropic model for fresh concrete, implemented in the material point method, predicts when flowing concrete comes to rest without ad hoc stopping criteria.
citation: '**Yu J.D.**, Chandra B.\*, Wilkes C., Zhao J.D., Soga K. (2027). *Cement and Concrete Composites*, 177, 106913.'
link: https://www.sciencedirect.com/science/article/pii/S0958946526004543
---

Our paper on modeling the flow and stoppage of fresh concrete has been accepted for publication in *Cement and Concrete Composites*. The work was carried out with Dr. Bodhinanda Chandra, Christopher Wilkes and Prof. Kenichi Soga at UC Berkeley, and Prof. Jidong Zhao at HKUST.

Fresh concrete is usually modeled as a viscoplastic fluid, which makes it hard to capture the moment the material stops flowing and starts to behave like a solid. We instead treat fresh concrete as an elasto-viscoplastic solid with a rate-dependent yield stress, so flow stoppage emerges naturally without ad hoc criteria or numerical regularization. A thixotropy law based on Roussel's model captures structural build-up (flocculation) at rest and breakdown (deflocculation) under shear. The model is implemented in the material point method (MPM) and verified and validated against Poiseuille flow, slump flow, L-box and V-funnel tests.

<video class="news-video" src="{{ '/images/news/2026-12-fresh-concrete.mp4' | relative_url }}" poster="{{ '/images/news/2026-12-fresh-concrete.jpg' | relative_url }}" autoplay muted loop playsinline controls preload="metadata"></video>
<p class="news-video__caption">MPM simulations of slump flow and L-box tests: the solid model without rest and after 600 s of rest (left and middle), compared with a conventional fluid model after 600 s of rest (right).</p>
