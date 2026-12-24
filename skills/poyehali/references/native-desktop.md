# Native desktop

Use this guidance for the desktop part of an application in any language, including a native host with an embedded web UI. Combine it with the profiles for the technologies actually used. Follow the chosen toolkit's threading and lifecycle rules. Include only guidance that applies to this app.

## Rules for the project

- Identify the supported operating systems, the owner of each window's state, and what survives closing a window or quitting the app. For a mixed app, describe which operations belong to the UI, native host, and any remote service, and how requests and errors cross those boundaries.
- Keep blocking I/O and expensive work off the UI thread. Return results through the toolkit's supported update mechanism. Check that the destination still exists and the result belongs to the current request before applying it.
- Name each task's owner and check what releasing its handle does in the selected toolkit. Define how cancellation, restart, and window close affect active tasks and child processes. Release subscriptions, buffers, and device handles on completion, failure, and cancellation. Bound pending work, including queued frames, or coalesce updates where safe.
- Keep selections, permissions, and folder associations tied to stable identifiers. Check that separate lookup tables agree on the same item. Reordering controls while keeping those mappings intact should preserve behavior. For saved data, verify that associations survive a restart.
- Compare buttons and shortcuts for the same operation using equivalent start and end events. Account for time spent making a selection separately. Distinguish input handling, UI construction, frame preparation, and presentation. Use platform evidence of displayed frames for FPS or input-to-display latency. Timing UI construction alone establishes neither.

## Checks and setup by mode

For rules mode, distinguish automated state and cancellation tests, integration checks with real dependencies, manual checks on supported systems or devices, and profiling when performance is in scope. Give each relevant scenario a trigger and observable outcome. For example, start a second request and let the first finish last. The newer result should remain visible.

For configs mode, wire only checks the selected environment can meaningfully run. Record display, device, and platform prerequisites for the rest.

For app mode, use the chosen toolkit. Open a local window, perform one interaction with a visible result, and verify the intended close behavior. For a hybrid app, exercise the host boundary when the chosen action uses it. If the required graphical session or device is unavailable, report the affected check as blocked and describe what was verified independently.
