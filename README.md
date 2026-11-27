<h1 align="center">Hi, I'm Gabriel</h1>

<p align="center">
  <b>Systems administrator who builds things.</b><br/>
  Linux infrastructure and observability by day. Rust data systems, live maps and applied machine learning the rest of the time.<br/>
  Based in Portugal.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust" />
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=000000" alt="Linux" />
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes" />
  <img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white" alt="Grafana" />
  <img src="https://img.shields.io/badge/OpenTelemetry-425CC7?style=flat-square&logo=opentelemetry&logoColor=white" alt="OpenTelemetry" />
  <img src="https://img.shields.io/badge/ClickHouse-FFCC01?style=flat-square&logo=clickhouse&logoColor=black" alt="ClickHouse" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="CUDA" />
</p>

## Featured

### [Relic](https://github.com/mrqs001/relic)

A live map of what the world is reporting. Relic follows Telegram channels and other sources, reads every message with an LLM, and places what happened on a map beside live ships and aircraft. If a place is ambiguous, the report stays unlocated instead of landing on a guessed point.

<p align="center">
  <a href="https://github.com/mrqs001/relic"><img src="https://raw.githubusercontent.com/mrqs001/relic/main/docs/images/map-and-feed.png" alt="Relic: reports placed on the map beside live aircraft and ships, with the feed" width="800"/></a>
</p>

<p align="center"><sub>Rust · React 19 · MapLibre · SQLite</sub></p>

## In the works

Two larger projects are private while I prepare them for a public release.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Corvus</h3>
      <img src="https://img.shields.io/badge/private-preparing_public_release-8957e5?style=flat-square&logo=github" alt="Private, preparing public release"/>
      <p><b>Find where a photo was taken, down to the street.</b></p>
      <p>Corvus narrows a region with a learned probability map, fetches street-level panoramas there live, matches the photo against them view by view, and checks the best matches geometrically. Every model runs locally on one GPU.</p>
      <ul>
        <li>217M street-level views in one Portugal index</li>
        <li>Rust service with CUDA kernels and AVX-512 search</li>
        <li>Being extended from Portugal to Europe</li>
      </ul>
      <sub>Rust · CUDA · LibTorch · MapLibre</sub>
    </td>
    <td width="50%" valign="top">
      <h3>Infrensic</h3>
      <img src="https://img.shields.io/badge/private-preparing_public_release-8957e5?style=flat-square&logo=github" alt="Private, preparing public release"/>
      <p><b>Monitoring for every app you run, built to be read by people and driven by AI.</b></p>
      <p>An agent on each host maps what runs and who talks to whom, across plain hosts, systemd services, containers and Kubernetes. Apps send their own metrics, logs and traces over OpenTelemetry.</p>
      <ul>
        <li>Rust agent and server on ClickHouse and PostgreSQL</li>
        <li>Each app is a project, with dashboards as JSON documents</li>
        <li>Dashboards you build by hand or let an AI write</li>
      </ul>
      <sub>Rust · ClickHouse · PostgreSQL · OTLP · React</sub>
    </td>
  </tr>
</table>

## Infrastructure and networking

| Project | What it does |
| --- | --- |
| [vpngate](https://github.com/mrqs001/vpngate) | A Linux gateway that turns VPN tunnels into one adaptive fetch endpoint or HTTP/CONNECT proxies. One static Go binary, kernel WireGuard, no per-tunnel daemons. |
| [vpner](https://github.com/mrqs001/vpner) | Runs an app, and everything it spawns, through a VPN inside an isolated network namespace, guarded by a fail-closed nftables killswitch. Rust. |
| [grafana-cloudflare-analytics-datasource](https://github.com/mrqs001/grafana-cloudflare-analytics-datasource) | A Grafana datasource that queries Cloudflare Analytics directly, without Prometheus or intermediate metric storage. Go and TypeScript. |
| [victoria-k3s-template](https://github.com/mrqs001/victoria-k3s-template) | A local k3s starter with VictoriaMetrics, VictoriaLogs, VictoriaTraces, Grafana and a correlated demo app. |
| [ltgm-template](https://github.com/mrqs001/ltgm-template) | A local Grafana, Loki, Tempo, Mimir and Alloy stack with correlated logs, metrics and traces, dashboards, and a FastAPI demo app. |

## More projects

| Project | What it does |
| --- | --- |
| [lucid](https://github.com/mrqs001/lucid) | Experimental lucid-dream induction: a Wear OS watch and an Android phone estimate REM sleep and give vibration cues. Kotlin. |
| [vboard-rs](https://github.com/mrqs001/vboard-rs) | A movable virtual keyboard for Linux. Rust, GTK3 and XDG desktop portal input. |
| [FlashFind](https://github.com/mrqs001/FlashFind) | A desktop file search app with cancellable scans and paginated results. Go and Fyne. |
| [PulseCSV](https://github.com/mrqs001/PulseCSV) | A Rust CSV processor for large datasets, with progress tracking and filtering. |
