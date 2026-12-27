# Surveillance Capitalism

**Data Observability, Privacy, and Digital Literacy**

This research investigates how personal data is collected, circulated, and interpreted within digital ecosystems, with particular attention to the otherwise opaque interactions between users, online services, and third-party tracking infrastructures.

The research has evolved from empirical investigations of web data collection to the study of surveillance-driven information exposure and, more recently, to semantic mediation for privacy awareness and informed decision-making.

## Research Evolution

| Year | Research Focus | Contribution |
| --- | --- | --- |
| 2024 | Web Data Collection and Tracking | Empirical observation of third-party data flows during web browsing and searching. |
| 2025 | Surveillance and Disinformation | Investigation of the relationship between behavioral profiling, personalized information exposure, and disinformation. |
| 2026 | Privacy Mediation and Digital Literacy | A methodology and architecture for transforming mobile network observations into interpretable privacy explanations. |

## Web Data Collection and Tracking

The foundational study examines network traffic generated during everyday web navigation and searching, making visible interactions with external analytics, advertising, recommendation, and tracking services.

<p align="center">
  <img src="assets/web-data-collection.png" alt="Third-party services contacted following a visit to samsung.com, as observed in the 2024 case study" width="750">
</p>
<p align="center"><em>External accesses upon visiting samsung.com — Figure 2 of the 2024 foundational paper.</em></p>

The study illustrates how a single browsing interaction can involve multiple external services, motivating greater transparency about the recipients and potential uses of personal data.

**Foundational paper:** *Surveillance Capitalism Revealed: Tracing the Hidden World of Web Data Collection* (2024).

**Recognition:** Best Paper Award — Data Science for Social Good (DS4SG), SBBD 2024.

## Surveillance and Disinformation

The second study extends the investigation beyond commercial personalization to the relationship between behavioral data collection, algorithmic targeting, and political information exposure.

Controlled browsing experiments involving three simulated user profiles examine differences in the content encountered across a two-week period. The study combines network observations and LLM-assisted content classification to investigate how surveillance-driven personalization may contribute to differential exposure to potentially disinformative material.

The findings motivate further investigation of the relationship between data collection, informational autonomy, and digital governance. Content classification is heuristic and does not independently establish the truth of each item or the intent of its distributor.

**Related paper:** *From Surveillance to Manipulation: How Data Collection Enables Targeted Disinformation* (2025).

## Privacy Mediation and Digital Literacy

The most recent study proposes a Privacy Mediation Architecture that connects observable mobile network signals to semantically meaningful privacy explanations. Its objective is to help users, particularly children and adolescents and their caregivers, understand otherwise invisible data collection practices and make more informed privacy decisions.

<p align="center">
  <img src="assets/privacy-mediation-methodology.png" alt="Five-step privacy mediation methodology: mobile traffic observation, knowledge attribution and enrichment, analytical inference, semantic mediation, and awareness and action" width="100%">
</p>
<p align="center"><em>Privacy mediation methodology — Figure 1 of the 2026 study.</em></p>

The approach integrates five stages:

1. **Mobile traffic observation:** capture observable communication metadata.
2. **Knowledge attribution and enrichment:** associate network destinations and patterns with privacy-relevant knowledge.
3. **Analytical inference:** identify patterns and indicators of potential privacy relevance.
4. **Semantic mediation:** translate technical observations into context-appropriate explanations.
5. **Awareness and action:** support reflection, digital literacy, and informed privacy choices.

An exploratory study involving ten parent-child pairs (20 participants) examined perceived clarity, understanding, usefulness, actionability, and trust. Participants' assessments were generally more favorable among caregivers than adolescents, highlighting the need for age-appropriate educational support. These preliminary findings do not establish causal effectiveness or generalizable behavioral change.

**Related paper:** *Privacy Mediation for Child Digital Literacy: Building Surveillance Awareness for Society* (2026).

## Connection to Data Observability and Decision Support

Data Observability & Transparency is a cross-cutting dimension of the broader research agenda. In this project, observability makes otherwise hidden data flows accessible to analysis; knowledge attribution and semantic mediation transform technical evidence into explanations that can support human understanding and decisions.

This connection brings together network data analysis, knowledge engineering, artificial intelligence, privacy, explainability, and responsible data governance. The distinction between observed evidence and inferred interpretations is central to the approach.

## Repository Structure

The repository organizes research artifacts by study and experimental scenario. The supporting materials of the foundational 2024 study are grouped separately from the figures used to present the broader research agenda.

```text
.
├── README.md
├── assets/
│   ├── web-data-collection.png
│   └── privacy-mediation-methodology.png
├── docs/
│   └── setup_proxy_server.docx
└── experiments/
    └── 2024-web-data-collection/
        ├── web-navigation/
        │   ├── samsung/
        │   └── globo.png
        ├── web-search/
        │   ├── paris6hotels/
        │   └── sony/
        └── personal-data/
```

## Research Artifacts

| Artifact | Description |
| --- | --- |
| [Experimental setup](docs/setup_proxy_server.docx) | Technical documentation for the proxy configuration used in the foundational study. |
| [Web navigation](experiments/2024-web-data-collection/web-navigation/) | Case-study materials associated with web browsing, including Samsung-related observations and a Globo illustration. |
| [Web search](experiments/2024-web-data-collection/web-search/) | Supporting materials associated with the Paris 6 Hotels and Sony search scenarios. |
| [Personal data](experiments/2024-web-data-collection/personal-data/) | Illustrations associated with location history and personal-data exports. |
| [Web data collection figure](assets/web-data-collection.png) | Third-party interactions observed during the web navigation case study. |
| [Privacy mediation methodology](assets/privacy-mediation-methodology.png) | The progression from network evidence to user-oriented privacy explanations. |

The experimental directories organize the legacy supporting material for the 2024 study. The methodology figure for the 2026 study is included in the presentation assets.

Research artifacts are intended for authorized, privacy-conscious investigation. Network metadata may support inferences about communication purposes, but does not by itself establish the precise contents of encrypted traffic or downstream uses of personal data. Any reuse of traffic captures should respect data minimization and the privacy of individuals.

## Research Papers

- **Medeiros, A. S. de; Glatzl Junior, L. A.; Lifschitz, S. (2024).** *Surveillance Capitalism Revealed: Tracing the Hidden World of Web Data Collection.* DS4SG, Brazilian Symposium on Databases (SBBD). [Proceedings](https://sol.sbc.org.br/index.php/sbbd_estendido/article/download/30818/30621) · [arXiv](https://arxiv.org/abs/2412.17944)
- **Seabra, A.; Cavalcante, C.; Lifschitz, S. (2025).** *From Surveillance to Manipulation: How Data Collection Enables Targeted Disinformation.* Companion Proceedings of the Brazilian Symposium on Databases (SBBD), pp. 302–313. [DOI](https://doi.org/10.5753/sbbd_estendido.2025.248200)
- **Seabra, A.; Cavalcante, C.; Lifschitz, S. (2026).** *Privacy Mediation for Child Digital Literacy: Building Surveillance Awareness for Society.* DS4SG / SBBD 2026.
