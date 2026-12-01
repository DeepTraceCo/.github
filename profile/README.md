<p align="center">
  <a href="https://deeptrace.co">
    <img src="https://raw.githubusercontent.com/DeepTraceCo/.github/main/profile/assets/deeptrace-logo.png" alt="DeepTrace" width="340">
  </a>
</p>

<p align="center">
  <strong>AI-assisted well-log digitization for oil and gas technical teams.</strong><br>
  Legacy TIFF and PDF scans in, reviewable, depth-calibrated LAS 2.0 out.
</p>

<p align="center">
  <a href="https://deeptrace.co"><b>Website</b></a> ·
  <a href="https://deeptrace.co/demo">Demo</a> ·
  <a href="https://deeptrace.co/specs">Technology</a> ·
  <a href="https://deeptrace.co/case-study">Case study</a> ·
  <a href="https://deeptrace.co/survey">Request access</a> ·
  <a href="https://deeptrace.co/contact">Contact</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/DeepTraceCo/.github/main/profile/assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/DeepTraceCo/.github/main/profile/assets/hero-light.svg">
  <img alt="Illustration: a scanned well log whose curves are redrawn as digital data and exported as LAS 2.0." src="https://raw.githubusercontent.com/DeepTraceCo/.github/main/profile/assets/hero-light.svg" width="100%">
</picture>

## Legacy well logs, ready for analysis

Much of the well-log record still exists only as scanned images that petrophysical software cannot read.
DeepTrace prepares those logs for analysis. Computer vision and multiple frontier AI models do the reading,
technical experts review the result, and the output is depth-calibrated LAS 2.0 that fits established
petrophysical workflows. The original imagery stays available throughout, so every value can be checked in context.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Well-log digitization</h3>
      Convert scanned curves into numerical data with depth and measurement scales, then export LAS 2.0 for use in petrophysical software.
    </td>
    <td width="50%" valign="top">
      <h3>Structured log annotation</h3>
      Identify curve tracks, headers and supporting text. Review and adjust the selected regions against the original scan.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>AI-assisted data extraction</h3>
      Multiple frontier AI models help read well identifiers, curve names, units and scale information from complex legacy documents.
    </td>
    <td width="50%" valign="top">
      <h3>Expert review and collaboration</h3>
      Keep source documents and processing results together in shared workspaces, where technical teams inspect, correct and review their logs.
    </td>
  </tr>
</table>

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/DeepTraceCo/.github/main/profile/assets/workflow-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/DeepTraceCo/.github/main/profile/assets/workflow-light.svg">
  <img alt="The DeepTrace workflow in seven steps: upload, auto-annotate, read with OCR, check scales, digitize, review overlay, export LAS 2.0." src="https://raw.githubusercontent.com/DeepTraceCo/.github/main/profile/assets/workflow-light.svg" width="100%">
</picture>

<details>
<summary><b>The seven steps</b></summary>
<br>

1. **Upload the raster.** Start with a scanned TIFF or PDF well log.
2. **Auto-annotation.** Locate log tracks, headers and text regions for review.
3. **Read with OCR.** Read well identifiers, curve names, units and printed scale values.
4. **Check the scales.** Confirm depth references, linear or logarithmic scales, and the neutron calibration basis.
5. **Digitize the curves.** Trace measurements against the calibrated depth and curve scales.
6. **Review the overlay.** Compare traces with the source and review gaps before accepting the output.
7. **Export LAS 2.0.** Named curves, units and depth values, with missing samples kept as NULL.

</details>

## Technology

A browser-based platform combining computer vision, multiple frontier AI models and scientific computing.

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-1c2128?style=flat-square&logo=python&logoColor=e8590c">
  <img alt="Flask" src="https://img.shields.io/badge/Flask-1c2128?style=flat-square&logo=flask&logoColor=e8590c">
  <img alt="React" src="https://img.shields.io/badge/React-1c2128?style=flat-square&logo=react&logoColor=e8590c">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-1c2128?style=flat-square&logo=typescript&logoColor=e8590c">
  <img alt="OpenCV" src="https://img.shields.io/badge/OpenCV-1c2128?style=flat-square&logo=opencv&logoColor=e8590c">
  <img alt="NumPy" src="https://img.shields.io/badge/NumPy-1c2128?style=flat-square&logo=numpy&logoColor=e8590c">
  <img alt="SciPy" src="https://img.shields.io/badge/SciPy-1c2128?style=flat-square&logo=scipy&logoColor=e8590c">
  <img alt="pandas" src="https://img.shields.io/badge/pandas-1c2128?style=flat-square&logo=pandas&logoColor=e8590c">
  <img alt="SQLAlchemy" src="https://img.shields.io/badge/SQLAlchemy-1c2128?style=flat-square&logo=sqlalchemy&logoColor=e8590c">
</p>

**Current release: DeepTrace 3.2.0** (November 2026), with digitizer engine 10 and OCR engine 2.

<p>
  <img alt="DeepTrace 3.2.0" src="https://img.shields.io/badge/DeepTrace-3.2.0-e8590c?style=flat-square&labelColor=1c2128">
  <img alt="Digitizer engine 10" src="https://img.shields.io/badge/digitizer_engine-10-e8590c?style=flat-square&labelColor=1c2128">
  <img alt="OCR engine 2" src="https://img.shields.io/badge/OCR_engine-2-e8590c?style=flat-square&labelColor=1c2128">
  <img alt="Output: LAS 2.0" src="https://img.shields.io/badge/output-LAS_2.0-e8590c?style=flat-square&labelColor=1c2128">
</p>

| In | Out | Review |
| --- | --- | --- |
| TIFF and PDF well logs, multi-page source files | LAS 2.0 curves with well identifiers, units and scales | Source imagery alongside the results, inspected and corrected by the user |

## Roadmap

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/DeepTraceCo/.github/main/profile/assets/roadmap-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/DeepTraceCo/.github/main/profile/assets/roadmap-light.svg">
  <img alt="Product roadmap. Phase 1, current: well-log digitization. Phase 2, work in progress: LAS analysis. Phase 3, work in progress: multi-LAS comparative analysis. Phase 4, planned: carbon credits." src="https://raw.githubusercontent.com/DeepTraceCo/.github/main/profile/assets/roadmap-light.svg" width="100%">
</picture>

Building on well-log digitization, the next phases connect analysis, comparison across wells and carbon-credit workflows,
with technical specialists staying in control of every decision.

## Work with us

Share your log formats, archive size and intended use, and we can scope an evaluation around your data
and the requirements of your technical team.

**[Request access →](https://deeptrace.co/survey)** &nbsp; · &nbsp; **[Contact us](https://deeptrace.co/contact)**

---

<p align="center"><sub>© 2026 DeepTrace Subsurface Co · <a href="https://deeptrace.co">deeptrace.co</a> · Graphics show illustrative data.</sub></p>
