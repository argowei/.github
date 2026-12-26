<p align="center">
  <a href="https://github.com/argowei/argowei"><img src="https://raw.githubusercontent.com/argowei/argowei/main/docs/assets/argowei-owl.png" alt="Argowei owl" width="118"></a>
</p>

<h1 align="center">Argowei</h1>
<p align="center">Self-hosted network inventory and experiments in device presence.</p>

<p align="center">
  <a href="https://argowei.github.io/">Try the demo</a> ·
  <a href="https://github.com/argowei/argowei">Explore the code</a> ·
  <a href="https://github.com/argowei/argowei/blob/main/docs/DEPLOYMENT.md">Deploy locally</a>
</p>

Argowei records devices, names and service changes on configured LAN interfaces.
The Rust API stores collector observations in PostgreSQL. The Angular dashboard
lets you inspect the evidence behind a device’s classification and presence.

## Explore the dashboard

The [interactive demo](https://argowei.github.io/) runs entirely in your browser
with [synthetic data](https://github.com/argowei/argowei.github.io). Open the
[timeline](https://argowei.github.io/events) to investigate a port change on the
build server, then compare the [inventory](https://argowei.github.io/devices)
with the [Argowei server’s view of the network](https://argowei.github.io/topology).
Reloading resets the demo.

## Reproduce a result

How long does it take to mark a device offline? In a
[controlled bridge experiment](https://github.com/argowei/argowei/blob/main/docs/PRESENCE-BRIDGE-LAB.md),
the three-miss, 90-second policy took **76.513–76.749 seconds** to confirm
one departure. The bounds reflect uncertainty in the reference timestamp.
The experiment measured a single virtual interface. Physical devices and
sleeping Wi-Fi clients require [independent field measurements](https://github.com/argowei/argowei/blob/main/docs/PRESENCE-FIELD-STUDY.md).

| Question | Evidence |
| --- | --- |
| Can I reproduce the delay? | [Replay the recorded observations offline](https://github.com/argowei/argowei/blob/main/docs/PRESENCE-BRIDGE-LAB.md#reproduce) and compare the [reference report](https://github.com/argowei/argowei/blob/main/docs/evidence/presence-bridge-replay-report.json). |
| How does changing the threshold affect errors? | [Compare policies on synthetic traces](https://github.com/argowei/argowei/blob/main/docs/PRESENCE-SWEEP.md). |
| What if a Wi-Fi observation is missing? | [Replay the synthetic Wi-Fi recording](https://github.com/argowei/argowei/blob/main/docs/WIFI-OBSERVATIONS.md#run-the-synthetic-replay) to inspect coverage gaps and advertised security. |

[Architecture](https://github.com/argowei/argowei/blob/main/docs/ARCHITECTURE.md) ·
[Contributing](https://github.com/argowei/.github/blob/main/CONTRIBUTING.md) ·
[Issues](https://github.com/argowei/argowei/issues) ·
[Security policy](https://github.com/argowei/.github/blob/main/SECURITY.md)
