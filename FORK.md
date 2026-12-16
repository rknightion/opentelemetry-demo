# Lab release process

The fork tracks stable OpenTelemetry Demo release tags. Four components differ.

* The frontend adds optional Grafana Faro sessions, errors and Web Vitals. Configure FARO_URL and FARO_APP_* in the deployment. Leave the URL empty to run upstream browser instrumentation alone. The OpenTelemetry browser SDK owns trace propagation and ignores telemetry exporters. API responses with 5xx status mark their span as failed.
* The chatbot adds ASGI middleware to Gradio with the existing tracer provider. HTTP methods keep span names bounded. ASGI send and receive events are excluded.

* The agent and tool server rely on FastMCP for native propagation. Both exclude the incompatible Traceloop MCP wrapper. The agent discovers the available tools at startup.

The release workflow checks daily. It applies changes between release tags with a three-way merge, leaving GitHub workflows and local actions under separate review. It opens a release PR on this fork. Conflicts fail visibly without publishing partial work. Resolve conflicts against the release tag, retain the lab changes, regenerate dependency locks when needed and review upstream CI changes separately.

Run the frontend lint and production build, install the chatbot requirements with hash checking and exercise Gradio before merging. A main branch release builds four ARM64 images for the lab. Deployment tags include the release, full commit SHA and component. Never deploy a moving latest tag. Verify all four images support the node architecture before advancing the chart. Keep the database major version independent of a chart change.

After deployment, check a browser product journey for Faro delivery, one trace provider and an API request with a trace parent. Confirm the same trace reaches a backend service. Check chatbot server spans and MCP discovery separately from the language model response. Compare fresh Knowledge Graph reports and equivalent traffic windows after rollout.
