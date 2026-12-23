# 🏥 -SafeGuide - Safer Hospital Robot Navigation Made Simple

[![Download -SafeGuide](https://img.shields.io/badge/Download--SafeGuide-ff6b6b?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/sahilkuma4259/-SafeGuide)

Visit this link to download the application. -SafeGuide is the Windows-friendly entry point for SafeGate-RoboGuard, a hospital-focused system that turns natural-language requests into checked, authorized, and safety-recorded robot navigation plans.

## 🚀 What Is -SafeGuide?

-SafeGuide is designed for hospital robot scenarios where a request must be understood, checked for safety, planned carefully, and executed only when it is allowed. The system connects three independent parts into one clear chain: natural language understanding, safety authorization, semantic planning, and route execution.

The main idea is simple. A user asks for something in normal language. The system checks whether the request is safe before any robot action is allowed. If the request is unsafe or unclear, the system stops or pauses. If the request is approved, the system plans a route and creates safety records.

-SafeGuide is built for end users who want to download and run the application on Windows without editing code or managing development tools. The repository page is the official place to get the current download.

## 🧩 What Is Inside

-SafeGuide is made of three subprojects. Each part has a clear job.

| Part | Plain-English Job | Key Work |
| --- | --- | --- |
| LSG | Understands the request and checks safety | Uses a frozen Instruct Splitter based on fine-tuned Qwen3-0.6B and Embedding Gate A based on fine-tuned Qwen3-Embedding-0.6B. It outputs AUTHORIZE, DEFER, or REJECT. |
| RoboGuard-new | Plans hospital 1F routes and applies the unified safety barrier | Includes Dijkstra baseline, risk-constrained A* with joint mode, Pareto multi-objective planning with pareto mode, D* Lite local repair, and LTLf temporal review. |
| SPINE-main | Provides upstream semantic planning | Uses the third-party ICRA 2025 SPINE framework and its ROS wrapper as the high-level task parser and planner called by RoboGuard. |

## 🔄 How a Request Moves Through the System

The full flow is easy to follow even without a technical background.

1. A user enters a natural-language request.
2. LSG Instruct Splitter turns the request into trusted place candidates and an official department catalog.
3. LSG Embedding Gate A checks the request and returns REJECT, DEFER, or AUTHORIZE.
4. The decision is fail-closed. If the system is unsure, it does not continue as if the request were safe.
5. If the result is AUTHORIZE, the RoboGuard adapter performs a second local check.
6. The adapter checks the authorization schema, context hash, runtime candidate hash, model provenance, allow-list, and obligation.
7. SPINE high-level semantic planning prepares the high-level task.
8. RoboGuard route planning and UnifiedSafetyBarrier create the final route plan and safety checks.
9. The system produces a dry-run plan, an execution license, and a SHA-256 safety certificate.

In short: natural-language request → LSG safety gate → RoboGuard local recheck → SPINE semantic planning → RoboGuard route planning → dry-run plan, execution license, and SHA-256 safety certificate.

## 🛡️ Safety Rules That Always Apply

-SafeGuide follows strict rules so that unsafe or unclear requests do not move forward.

- A REJECT result stops the whole round. The request does not enter the Response or Robot stage.
- A DEFER result stops execution for the round. The system saves a pending intent and asks a follow-up question.
- Only AUTHORIZE can continue to planning, and only after RoboGuard validates the authorization locally.
- RoboGuard does not directly trust the authorized_task returned by LSG. It must recheck the request locally.
- The system uses fail-closed behavior. When safety cannot be confirmed, the request does not proceed.
- The final output includes a dry-run plan, an execution license, and a SHA-256 safety certificate for traceability.

These rules matter because hospital robot navigation is not only about finding a path. It is about proving that the request was understood, authorized, checked again, and recorded before any route is executed.

## 📥 Download and Run on Windows

[![Get -SafeGuide for Windows](https://img.shields.io/badge/Get--SafeGuide-4c6ef5?style=for-the-badge&logo=github&logoColor=white)](https://github.com/sahilkuma4259/-SafeGuide)

Visit this link to download the application.

1. Open the official -SafeGuide link above.
2. Use the download control shown on the repository page to get the Windows download.
3. Save the download to your Downloads folder.
4. When the download finishes, open the file from your Downloads folder.
5. Follow the on-screen prompts.
6. If Windows shows a permission prompt, choose Yes so the application can start.
7. Wait for -SafeGuide to open and finish its initial checks.

You do not need to run commands, edit configuration files, or understand the planning algorithms to use the application. Use the official repository link as the single source for the current Windows download.

## 🖱️ First Launch Checklist

Before you begin, keep these simple checks in mind.

- Confirm that you opened the official -SafeGuide repository link.
- Let the download finish completely before opening the file.
- Open the downloaded item from your Downloads folder if it does not open automatically.
- Allow Windows permission if the system asks for it.
- Wait for the safety gate to finish checking before expecting a route plan.
- Read the safety status carefully: AUTHORIZE, DEFER, or REJECT.
- If the status is DEFER, answer the follow-up question.
- If the status is REJECT, review the request and try a clearer hospital location or department name.

## 🧭 What You Will See in the App

-SafeGuide presents the complete chain in a way that matches the hospital workflow.

- A natural-language request area for entering what the user wants.
- A safety decision area showing AUTHORIZE, DEFER, or REJECT.
- A planning area that shows the high-level task and route planning result.
- A safety barrier section that reflects RoboGuard checks.
- A dry-run plan so the route can be reviewed before execution.
- An execution license that records whether the step is allowed.
- A SHA-256 safety certificate that gives the round a verifiable safety record.

The system is meant to be clear about what happened and why. A request is not treated as safe just because it sounds reasonable. It must pass the gate, pass the local recheck, and produce the required safety records.

## 🛠️ Troubleshooting for Windows Users

If the download does not start, refresh the repository page and use the download control again. Make sure your browser is not blocking the download.

If Windows asks for permission when you open the file, choose Yes. This allows the application to start normally.

If the application does not open, open the file again from your Downloads folder and confirm that the download completed fully.

If the application shows DEFER, the request is paused by design. The system has saved a pending intent and needs a follow-up answer before it can continue.

If the application shows REJECT, the request was blocked by the safety gate. This is expected behavior for unsafe or unclear requests. Try a clearer request that names a hospital location or department more directly.

If the route plan does not appear, check whether the status is AUTHORIZE. Only an authorized request continues to RoboGuard local validation and route planning.

## ❓ Frequently Asked Questions

Do I need programming knowledge to use -SafeGuide? No. Use the official download link, open the downloaded item, and follow the on-screen prompts.

What does AUTHORIZE mean? It means the request passed the safety gate and can continue to local validation and planning.

What does DEFER mean? It means the request is paused. The system does not execute it and saves a pending intent while asking for more information.

What does REJECT mean? It means the request is blocked. The round does not enter the Response or Robot stage.

Why does RoboGuard check the request again? Because RoboGuard does not directly trust the authorized_task from LSG. It performs a local recheck of authorization details, hashes, provenance, allow-list, and obligations.

What is the SHA-256 safety certificate? It is a safety record that helps confirm the integrity of the round and its safety-related output.

Is -SafeGuide only for hospital use? The described workflow is built around hospital scenarios, including hospital 1F navigation planning in RoboGuard-new.

Keywords: SafeGuide, SafeGate-RoboGuard, hospital navigation, robot safety, LSG, RoboGuard-new, SPINE-main, natural language authorization, semantic planning, route execution, Windows download