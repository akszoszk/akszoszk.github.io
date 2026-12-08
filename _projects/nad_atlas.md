---
layout: page
title: "NAD Atlas: Global Net Auditory Distance Calculator & World Map"
description: "Multilingual Net Auditory Distance (NAD) phonotactic calculator and interactive world language atlas covering 2,186 languages"
img: assets/img/nad_atlas_card.png
importance: 1
category: work
related_publications: false
---

<div class="row">
    <div class="col-sm-12 mt-4 mt-md-0">

        <p><strong>Live Application:</strong> <a href="https://akszoszk.github.io/nad-atlas/" target="_blank" rel="noopener"><strong>https://akszoszk.github.io/nad-atlas/</strong></a> &nbsp;&middot;&nbsp; <strong>Source Code &amp; Data:</strong> <a href="https://github.com/akszoszk/nad-atlas" target="_blank" rel="noopener">github.com/akszoszk/nad-atlas</a></p>

        <p><strong>NAD Atlas</strong> is a modern, fully static web platform for cross-linguistic phonotactic research built around <strong>Net Auditory Distance (NAD)</strong> within <strong>Beats-and-Binding (B&amp;B) Phonology</strong> (Dziubalska-Kołaczyk, 2002, 2009, 2014, 2019). Developed at Adam Mickiewicz University in Poznań, NAD Atlas builds directly on the pioneering AMU NAD Phonotactic Calculator (v1; Dziubalska-Kołaczyk, Pietrala, Aperliński, &amp; Krynicki, 2014), preserving <strong>100% computational parity (42/42 automated verification tests)</strong> while expanding coverage from 11 manually curated UAM reference profiles to <strong>2,186 world languages</strong> (including <strong>2,181 geolocated languages</strong> on an interactive world map).</p>

        <div class="row mt-3">
            <div class="col-sm mt-3 mt-md-0">
                {% include figure.liquid path="assets/img/nad_atlas_map.png" title="NAD Atlas Interactive World Language Map" class="img-fluid rounded z-depth-1" %}
            </div>
        </div>
        <div class="caption">
            Interactive World Language Map in NAD Atlas displaying 2,181 geolocated languages across six Glottolog macroareas, with filtering by provenance tier, language family, and regional concentration.
        </div>

        <h4>Key Features</h4>
        <ul>
            <li><strong>Global Coverage with Transparent Provenance:</strong> Combines 11 <em>UAM Curated Reference</em> profiles (English, Polish, German, Ukrainian, Russian, Croatian, Belarusian, Georgian, Turkish, Slovak draft, and a Universal IPA Sandbox) with 2,175 <em>PHOIBLE 2.0 Auto-Mapped</em> language inventories linked to Glottolog metadata and primary grammar citations.</li>
            <li><strong>Basic &amp; Extended NAD Modes:</strong> Instant toggle between <strong>Basic (Classic 2014)</strong> NAD (5&times;5 scale using a generic vowel <code>V</code>) and <strong>Extended (Revised 2019+)</strong> NAD (fine-grained 17&times;9 scale incorporating language-specific vowel features).</li>
            <li><strong>Research &amp; Analysis Modules:</strong> Supports all six B&amp;B word positions (<code>CCV</code>, <code>CCCV</code>, <code>VCCV</code>, <code>VCCCV</code>, <code>VCC</code>, <code>VCCC</code>), optional <strong>(mor)phonotactic status tagging</strong> (<em>Phonotactic</em> / <em>Morphonotactic</em> / <em>Both</em>), <strong>Preferability Index (NAD Product)</strong> sorting, component-level MOA/POA/S/O breakdowns, live-editable IPA matrices, and Excel-ready <strong>CSV/JSON export</strong>.</li>
            <li><strong>Interactive World Map:</strong> Explore 2,181 geolocated languages by macroarea, concentration density, language family, or provenance tier, and launch any language directly in the calculator.</li>
        </ul>

        <div class="row mt-3">
            <div class="col-sm mt-3 mt-md-0">
                {% include figure.liquid path="assets/img/nad_atlas_calculator.png" title="NAD Atlas Calculator Workspace" class="img-fluid rounded z-depth-1" %}
            </div>
        </div>
        <div class="caption">
            NAD Atlas Calculator workspace featuring language selection across 2,186 inventories, Basic/Extended NAD toggle, optional (mor)phonotactic tagging, and a live-editable IPA/MOA/POA matrix.
        </div>

        <h4>Methodology</h4>

        <h5>1. Net Auditory Distance (Beats-and-Binding Phonology)</h5>
        <p>Without assuming syllable trees, NAD quantifies the perceptual contrast between adjacent segments using absolute differences in <strong>Manner of Articulation (MOA)</strong>, <strong>Place of Articulation (POA)</strong>, and the <strong>Sonorant/Obstruent (S/O)</strong> distinction (<code>S/O = 1</code> when one segment is an obstruent and the other is a sonorant; <code>0</code> otherwise):</p>
        <ul>
            <li><strong>Adjacent consonants:</strong> <code>NAD(C1, C2) = |MOA1 &minus; MOA2| + |POA1 &minus; POA2| + S/O</code></li>
            <li><strong>Basic / Classic NAD (Dziubalska-Kołaczyk 2014):</strong> 5-point MOA &times; 5-point POA scale with a generic vowel <code>V</code> (POA omitted for generic <code>V</code>): <code>NAD(C, V) = |MOA_C &minus; MOA_V| + S/O</code></li>
            <li><strong>Extended / Revised NAD (Dziubalska-Kołaczyk 2019+):</strong> 17-point MOA scale (separating voiceless/voiced obstruents, sonorants, and five vowel-height levels) &times; 9-point POA scale with individual vowels: <code>NAD(C, V) = |MOA_C &minus; MOA_V| + |POA_C &minus; POA_V| + S/O</code></li>
        </ul>

        <p>A cluster is evaluated as <strong>preferred (unmarked)</strong> when its internal consonant distances and boundary consonant&ndash;vowel distances satisfy the positional well-formedness inequalities:</p>

        <div class="table-responsive">
            <table class="table table-sm table-bordered">
                <thead>
                    <tr>
                        <th>Position</th>
                        <th>Structure</th>
                        <th>Well-Formedness Condition (Preferred = Yes)</th>
                        <th>NAD Product</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td>Initial Double</td>
                        <td><code>CCV</code></td>
                        <td><code>NAD(C1, C2) &ge; NAD(C2, V)</code></td>
                        <td><code>NAD(C1, C2) &minus; NAD(C2, V)</code></td>
                    </tr>
                    <tr>
                        <td>Final Double</td>
                        <td><code>VCC</code></td>
                        <td><code>NAD(C1, C2) &ge; NAD(V, C1)</code></td>
                        <td><code>NAD(C1, C2) &minus; NAD(V, C1)</code></td>
                    </tr>
                    <tr>
                        <td>Medial Double</td>
                        <td><code>VCCV</code></td>
                        <td><code>NAD(V, C1) &ge; NAD(C1, C2) &lt; NAD(C2, V)</code> &amp; <code>NAD(C1, C2) &gt; 0</code></td>
                        <td><code>((VC &minus; C1C2) + (CV &minus; C1C2)) / 2</code></td>
                    </tr>
                    <tr>
                        <td>Initial Triple</td>
                        <td><code>CCCV</code></td>
                        <td><code>NAD(C1, C2) &lt; NAD(C2, C3) &ge; NAD(C3, V)</code></td>
                        <td><code>((C2C3 &minus; C1C2) + (C2C3 &minus; CV)) / 2</code></td>
                    </tr>
                    <tr>
                        <td>Final Triple</td>
                        <td><code>VCCC</code></td>
                        <td><code>NAD(V, C1) &le; NAD(C1, C2) &gt; NAD(C2, C3)</code></td>
                        <td><code>((C1C2 &minus; VC) + (C1C2 &minus; C2C3)) / 2</code></td>
                    </tr>
                    <tr>
                        <td>Medial Triple</td>
                        <td><code>VCCCV</code></td>
                        <td><code>NAD(V, C1) &ge; NAD(C1, C2)</code> &amp; <code>NAD(C2, C3) &lt; NAD(C3, V)</code></td>
                        <td><em>not defined (&mdash;)</em></td>
                    </tr>
                </tbody>
            </table>
        </div>

        <h5 class="mt-4">2. AccStack / BootLoops-Inspired Provenance &amp; Validation Protocol</h5>
        <p>Adapting open-provenance and verification principles from <a href="https://accstack.org/" target="_blank" rel="noopener"><strong>AccStack</strong></a> (Schwartz, Ryan, Gordon, Pater, &amp; Hyman, 2026) and <a href="https://bootloops.ai/" target="_blank" rel="noopener"><strong>BootLoops</strong></a> (<a href="https://github.com/BootLoops-ai/bootloops" target="_blank" rel="noopener">@BootLoops-ai</a>; Schwartz, 2026), NAD Atlas scales across world phonological inventories with reproducible computational safeguards:</p>
        <ul>
            <li><strong>Deterministic Feature Mapping:</strong> MOA, POA, and S/O values for all 2,175 <strong>PHOIBLE 2.0</strong> languages (Moran &amp; McCloy, 2019) are computed deterministically from PHOIBLE's 37 distinctive features via auditable scripts and linked to <strong>Glottolog 5.3</strong> (Hammarström et al., 2026) coordinates and primary source grammars.</li>
            <li><strong>Planted-Truth Validation:</strong> The deterministic mapper was audited against manually curated UAM Polish (<code>pl-new</code>) and English (<code>eng-new</code>) inventories, achieving <strong>100% agreement (43/43 overlapping phonemes across SON, MOA, and POA)</strong>, alongside <strong>42/42 automated parity tests</strong> matching the original AMU NAD Calculator (<code>apiejh/kalkulator_NAD</code>).</li>
            <li><strong>Expert-in-the-Loop Curation:</strong> Every language displays its provenance tier and primary bibliographic sources; linguists can adjust MOA/POA values live in the browser and export verified JSON profiles for inclusion in the <em>UAM Curated</em> collection.</li>
        </ul>

        <h4 class="mt-4">Credits &amp; Key References</h4>
        <ul>
            <li>Dziubalska-Kołaczyk, K. (2014). <em>Explaining phonotactics using NAD</em>. Language Sciences, 46, 6&ndash;17.</li>
            <li>Dziubalska-Kołaczyk, K., Pietrala, D., &amp; Aperliński, G. (2014). <em>The NAD Phonotactic Calculator &ndash; an online tool to calculate cluster preference in English, Polish and other languages</em>. AMU Poznań.</li>
            <li>Dziubalska-Kołaczyk, K. (2019). <em>On the structure, survival and change of consonant clusters</em>. Folia Linguistica Historica, 40(1), 107&ndash;127.</li>
            <li>Moran, S., &amp; McCloy, D. (Eds.). (2019). <em>PHOIBLE 2.0</em>. Max Planck Institute for the Science of Human History. <a href="https://phoible.org/" target="_blank" rel="noopener">https://phoible.org/</a></li>
            <li>Hammarström, H., Forkel, R., Haspelmath, M., &amp; Bank, S. (2026). <em>Glottolog 5.3</em>. Max Planck Institute for Evolutionary Anthropology. <a href="https://glottolog.org/" target="_blank" rel="noopener">https://glottolog.org/</a></li>
            <li>Schwartz, M. D., Ryan, K. M., Gordon, M. K., Pater, J., &amp; Hyman, L. M. (2026). <em>AccStack: An agentically compiled catalog of word stress and tone, with sources</em>. <a href="https://accstack.org/" target="_blank" rel="noopener">https://accstack.org/</a></li>
            <li>Schwartz, M. D. (2026). <em>BootLoops: an LLM-driven toolkit for exact quantitative science</em>. arXiv preprint <a href="https://arxiv.org/abs/2610.02286" target="_blank" rel="noopener">arXiv:2610.02286</a> &middot; Software: <a href="https://bootloops.ai/" target="_blank" rel="noopener">https://bootloops.ai/</a></li>
        </ul>

        <p class="mt-4" style="font-size: 0.9em; color: #666;">#NADAtlas #AccStack #BootLoops #Phonotactics #NaturalLinguistics</p>

    </div>

</div>
