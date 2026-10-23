<p><img src="assets/ctk-mark.svg" width="54" height="54" alt="CoreTrailKit"></p>

# CoreTrailKit

### Less guessing. More knowing.

Watch local services. See what changed. Follow the evidence.

**[Download for macOS](https://coretrailkit.com/download)** · [Documentation](https://coretrailkit.com/docs) · [Runnable examples](https://github.com/CoreTrailLabs/ctk-examples) · [Report a bug](https://github.com/CoreTrailLabs/CoreTrailKit/issues/new/choose)

CoreTrailKit (CTK) is a desktop app for developers working with local repositories and services. Instead of reconstructing an incident from scattered terminal windows, inspect service state, reported health, alarms and event history in one workspace.

This is CTK's public product and feedback repository, **not the desktop application's source code**. The application remains proprietary. The separate [ctk-examples](https://github.com/CoreTrailLabs/ctk-examples) repository contains MIT-licensed demo code.

![CTK investigating an order worker memory failure](assets/overview.webp)

*Actual CTK screen from a controlled local demo; no customer data. A running service and a passing health check are different observations.*

## Try it with one project

1. [Download and install CTK](https://coretrailkit.com/download). The current release supports **macOS on Apple Silicon**. Intel Macs and Windows are not supported yet.
2. Open the app and sign in through your browser. Downloading is public; using the app requires an account.
3. Connect a local project folder. Connecting a repository does not start a watch.
4. Choose how the project runs and start watching:
   - **Already running** observes matching local processes without starting them.
   - **Docker** reads the project's existing Compose containers. Start your containers separately; CTK does not run Compose for you.
   - **Start with Toolkit** runs the repository's `package.json` start script. Stopping this watch stops the process CTK launched.
   - **Kubernetes** reads a selected context and namespace on the Team plan.
5. Inspect **Overview**, **Alarms** and **Timeline**. For related repositories, use **Relational** and inspect the source records behind an exchange.

Free includes Already running. Docker and Start with Toolkit require Developer or Team; Kubernetes requires Team. See [current plans](https://coretrailkit.com/pricing). If you're evaluating these examples, **GITHUB30** offers one month of Developer access, subject to account eligibility. It cannot be stacked with another introductory promo.

Need a reproducible starting point? Try the [bounded Docker memory-failure example](https://github.com/CoreTrailLabs/ctk-examples/tree/main/docker-memory) or [three-project HTTP correlation example](https://github.com/CoreTrailLabs/ctk-examples/tree/main/cross-repository).

## See a real investigation

### A worker stops while other services keep running

Inspect the Docker-reported memory failure, make a source change, then check the recovered service state.

[![Watch the service investigation](assets/docker-walkthrough.webp)](https://coretrailkit.com/resources/docker-oom-investigation)

[Watch the video and read the walkthrough](https://coretrailkit.com/resources/docker-oom-investigation)

### One order crosses three repositories

Follow a correlation key from storefront to orders to payments. Open the flagged payment exchange and inspect its matching send/receive records.

[![Watch the cross-repository investigation](assets/relations-walkthrough.webp)](https://coretrailkit.com/resources/cross-repository-investigation)

[Watch the video and read the walkthrough](https://coretrailkit.com/resources/cross-repository-investigation)

These are controlled local demonstrations, not independent customer case studies. The runnable examples reproduce the underlying ideas with a smaller workload; they are not an exact copy of every service shown in the videos.

## What CTK does—and doesn't—claim

- **Running is not automatically healthy.** A green health mark requires a passing health check. A process without a health check stays a state observation.
- **A reported cause is not a guessed root cause.** CTK preserves causes such as Docker's OOM flag, exit codes and health-check output. Missing evidence stays missing.
- **Correlation needs evidence.** Cross-repository records can come from supported `.ctk/relation.json` input. Matching send/receive records do not prove that a business operation succeeded. This is not automatic tracing of every request.
- **CTK is not an automatic code repair tool.** You investigate, edit your code, restart the workload and verify the result.
- **Your workspace stays local.** Repository names and paths, source code, logs and observation history are not uploaded to CTK's account service. That service handles sign-in, entitlements and repository/service usage counts. [Read the manual](https://coretrailkit.com/docs).

## Feedback

Have you connected a project and started a watch? Tell us what context you still had to find elsewhere.

- [Report a reproducible bug](https://github.com/CoreTrailLabs/CoreTrailKit/issues/new?template=bug_report.yml).
- [Ask a question or suggest an improvement](https://github.com/CoreTrailLabs/CoreTrailKit/issues/new?template=feedback.yml).
- For private support or security reports, contact [info@coretrailkit.com](mailto:info@coretrailkit.com). **Do not publish credentials, personal data, private source code, full environment files or unredacted logs.**

Please do not post CTK promotions in other projects' issue trackers. Use this repository for CTK-specific feedback.

Built by [Core Trail Labs DOO](https://coretrailabs.com/) · [Website](https://coretrailkit.com/) · [Türkçe rehber](https://coretrailkit.com/tr/docs)
