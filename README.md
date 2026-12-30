> **[简体中文企业接入指南与免费试跑 (README_CN.md)](./README_CN.md)** · **[中国企业断网专线 & 人民币通道](https://physmatlab.com/cn-enterprise.html)**

<div align="center">

# PhysMat 4-Modality Physical Sensor Dataset (v1.0.0)

**6.29M FP64-Audited Pixels · 0 Conservation Violations · 24 Synchronized Scenes (96 Frames) + 50,000-Row Calibration Grid**

[![Release v1.0.0](https://img.shields.io/badge/Release-v1.0.0_Parquet-0E0E0E?style=for-the-badge&logo=github&logoColor=5EEAD4)](https://github.com/physmat-lab/physmat-4modality-50k-dataset/releases/tag/v1.0.0)
[![Pixels Audited](https://img.shields.io/badge/FP64_Audit-6.29M_px_·_0_Violations-0E0E0E?style=for-the-badge&logoColor=E5C185)](https://physmatlab.com/benchmarks.html)
[![License](https://img.shields.io/badge/License-CC--BY--NC--4.0-0E0E0E?style=for-the-badge&logoColor=FAFAFA)](./LICENSE)

</div>

<p align="center">
  <img src="https://physmatlab.com/assets/showcase/quad_thermal_valve.png" alt="Synchronized 4-Modality Industrial Thermal Valve (585K)" width="100%" />
</p>

## Why This Dataset Exists

Embodied AI and robotics perception models trained on heuristic rainbow-colormap "thermal" renders or uncalibrated RGB data suffer severe sim-to-real drift on real LWIR bolometers and DoFP polarization cameras. This open release provides **pixel-registered four-modality ground truth** with machine-checked physical invariants across every single pixel.

| Audit Metric | Measured Value | Verification Tool |
| :--- | :--- | :--- |
| **Synchronized Frames** | 24 scenes × 4 modalities = **96 frames** | Sub-pixel aligned |
| **Calibration Table** | **50,000 rows** stratified 4D SSS optical grid | Apache Parquet |
| **Polarization Passivity** | **0 violations** / 6,291,456 px (0.000%) | [physdata-lint (MIT)](https://github.com/physmat-lab/physdata-lint) |
| **Thermal LWIR Band** | **8–14 μm radiometric** (256K–585K) | Emissivity-coupled |
| **White-Furnace Energy** | Strictly **≤ 1.000** (0 NaN / 0 Inf) | FP64 full-frame pass |

## 30-Second Quickstart

```bash
# 1. Download open v1.0.0 release artifacts
gh release download v1.0.0 -R physmat-lab/physmat-4modality-50k-dataset

# 2. Inspect calibration Parquet in Python
python -c "import pyarrow.parquet as pq; t = pq.read_table('physmat_4d_sss_50k.parquet'); print(t.num_rows, t.column_names)"
```

<p align="center">
  <img src="https://physmatlab.com/assets/showcase/quad_jade_4mod.png" alt="Imperial Jade 4-Modality Conservation Plate" width="100%" />
</p>

## License & Commercial Custom Pipelines

- **Research & Local Verification**: Permanently free under `CC-BY-NC-4.0` (see `LICENSE`).
- **Commercial B2B Pipelines**: Custom CAD assemblies, calibrated camera intrinsics, and million-frame Parquet/WebDataset delivery under Mutual NDA ([72h Hybrid Data PoC](https://physmatlab.com/enterprise.html?track=four_modality)).

---

### Part of the PhysMat Lab Open-Core Ecosystem

- **Interactive Web Sandbox**: [Read the 4-Modality Conservation Engineering Report](https://physmatlab.com/blog_physical_ai_conservation.html)
- **Zero-Login 17-Tool MCP**: `https://api.physmatlab.com/mcp` ([Setup Guide](https://physmatlab.com/mcp.html))
- **Engineering Benchmarks & Journal**: [physmatlab.com/blog.html](https://physmatlab.com/blog.html)
- **Support & Commercial Licensing**: `hello@physmatlab.com` · `licensing@physmatlab.com`
