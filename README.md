# Guiding the Conversation

Companion repository for _Guiding the Conversation: Exploring the Design Space for Faceted Interfaces in Generative AI_ by Adam Yu and Tony Russell-Rose, a short paper accepted at CHIIR 2027.

The paper proposes an eight-dimensional design space for faceted guidance in conversational generative AI. A formative mixed-methods study with 33 participants compared five faceted configurations with a conversational baseline. The configurations explore three dimensions of the design space: presentation timing, update policy, and context sensitivity.

## Study materials

| Material                                                  | Contents                                                                                                          |
| --------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| [Task Scenario](study-materials/task-scenario.md)         | Standardised dinner-planning task, starting prompt, and instructions for each condition.                          |
| [Interview Guide](study-materials/interview-guide.md)     | Questions and follow-ups about presentation timing, context sensitivity, facet updates, mental effort, and trust. |
| [Evaluation Survey](study-materials/evaluation-survey.md) | Blank post-condition questionnaire for perceived usability (UMUX-LITE), mental effort (Paas), and trust (S-TIAS). |

## Prototype conditions

| Route     | Presentation timing       | Context sensitivity | Update policy                                                         |
| --------- | ------------------------- | ------------------- | --------------------------------------------------------------------- |
| `/proto0` | Conversational baseline   | —                   | —                                                                     |
| `/proto1` | Before prompt composition | Context-free        | Fixed                                                                 |
| `/proto2` | During prompt composition | Context-sensitive   | Updates during the first composition and stays fixed after submission |
| `/proto3` | During prompt composition | Context-sensitive   | Updates during composition on each turn                               |
| `/proto4` | After response generation | Context-sensitive   | Generated once and stays fixed                                        |
| `/proto5` | After response generation | Context-sensitive   | Updates after each response                                           |

Facet selections add instructions to the request sent to Gemini. The conversation displays the original prompt. See the [prototype specification](PROTOTYPE.md) for implementation details.

## Run locally

You’ll need Node.js 20.9 or newer, npm, and a [Google AI Studio](https://aistudio.google.com/) API key.

```bash
npm ci
cp -n .env.example .env.local
```

Set `GEMINI_API_KEY` in `.env.local`. For a local demo, leave both Supabase settings blank so telemetry is not persisted. The app uses `gemini-3.1-flash-lite` for chat and contextual facet generation.

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000), enter a synthetic participant ID such as `demo`, and choose a prototype.

## Study telemetry

With Supabase configured, the app can store participant IDs, raw prompts, facet suggestions and selections, and interaction timing. See the [telemetry documentation](TELEMETRY.md) for the schema, event definitions, and setup. The public study materials contain the task and blank instruments.

## Repository structure

| Path                                 | Contents                                            |
| ------------------------------------ | --------------------------------------------------- |
| [study-materials/](study-materials/) | Task instructions and blank study instruments       |
| [src/app/](src/app/)                 | Prototype directory, six interfaces, and API routes |
| [src/components/](src/components/)   | Shared task reminder                                |
| [src/utils/](src/utils/)             | Telemetry and layout utilities                      |
| [public/](public/)                   | App assets                                          |

## Cite the paper

Adam Yu and Tony Russell-Rose. 2027. _Guiding the Conversation: Exploring the Design Space for Faceted Interfaces in Generative AI._ In ACM SIGIR Conference on Human Information Interaction and Retrieval (CHIIR ’27), March 7–11, 2027, Berlin, Germany. ACM, New York, NY, USA, 5 pages.
