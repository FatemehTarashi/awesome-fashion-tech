# Awesome Fashion Tech [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of open-source software, CAD tools, datasets, and research papers covering computational garment design, 2D/3D pattern making, cloth simulation, and virtual try-on.

Contributions are welcome. Keep descriptions concise, factual, and non-promotional.

## Contents

- [Open-Source Pattern Making & Simulation](#open-source-pattern-making--simulation)
- [Computational Garment & Virtual Try-On Research](#computational-garment--virtual-try-on-research)
- [Commercial 2D/3D CAD & Cloth Simulation](#commercial-2d3d-cad--cloth-simulation)
- [Datasets](#datasets)
- [Body Scanning, Fit & Materials](#body-scanning-fit--materials)
- [Digital Fashion & Avatars](#digital-fashion--avatars)
- [PLM & Supply Chain](#plm--supply-chain)
- [Awesome Lists](#awesome-lists)
- [Learning Resources](#learning-resources)
- [Events & Publications](#events--publications)

## Open-Source Pattern Making & Simulation

- [Blender](https://www.blender.org/) - Open-source 3D modeling, cloth simulation, and rendering suite.
- [FreeSewing](https://freesewing.org/) - Parametric made-to-measure sewing pattern library written in JavaScript.
- [GarmentCode](https://github.com/maria-korosteleva/GarmentCode) - Modular Python framework for designing parametric 2D sewing patterns with automated 3D XPBD draping (ETH Zürich).
- [OpenPattern](https://github.com/fmetivier/OpenPattern) - Python library for drafting 1:1 scale bespoke sewing patterns exported to SVG and PDF.
- [Seamly2D](https://seamly.io/) ([GitHub](https://github.com/FashionFreedom/Seamly2D)) - Cross-platform open-source pattern-making software based on custom body measurements (GPLv3+).
- [Style3D Simulator](https://github.com/Style3D/style3d-sim) - CUDA-accelerated physics solver for cloth, particles, and soft-body simulation.
- [Valentina](https://smart-pattern.com.ua/en/valentina/download/) ([Project Page](https://valentinaproject.bitbucket.io/)) - Open-source parametric pattern-drafting software.

## Computational Garment & Virtual Try-On Research

- [GarmageNet](https://github.com/Style3D/garmagenet-impl) - Multimodal generative framework for sewing pattern design and 3D garment modeling (SIGGRAPH Asia 2025).
- [GarmentDiffusion](https://github.com/Shenfu-Research/GarmentDiffusion) - Diffusion transformer for vectorized 3D garment sewing pattern generation.
- [HR-VITON](https://github.com/sangyun884/HR-VITON) - High-resolution image-based virtual try-on model.
- [IDM-VTON](https://github.com/yisol/IDM-VTON) - Diffusion-based virtual try-on architecture.
- [OOTDiffusion](https://github.com/levihsu/OOTDiffusion) - Outfitting fusion model for controllable virtual try-on.
- [OpenTryOn](https://github.com/tryonlabs/opentryon) - Open-source toolkit for garment segmentation, human parsing, and virtual try-on.
- [Sewformer](https://github.com/sail-sg/sewformer) - Transformer model predicting 2D garment sewing patterns from single images.
- [StableVITON](https://github.com/rlawjdghek/StableVITON) - Latent diffusion model learning semantic correspondence for virtual try-on.
- [SwiftTailor](https://github.com/Qualcomm-AI-research/garment-gen) - 3D garment generation using geometry image representation (CVPR 2026).
- [VITON-HD](https://github.com/shadow2496/VITON-HD) - High-resolution virtual try-on model and benchmark.

## Commercial 2D/3D CAD & Cloth Simulation

- [Assyst](https://style3d-assyst.com/) - 2D/3D CAD and digital product development software for apparel production.
- [Browzwear VStitcher](https://browzwear.com/products/vstitcher/) - 3D apparel design, fitting, and visualization software.
- [CLO](https://www.clo3d.com/) - 3D garment simulation and pattern prototyping software (academic pricing available).
- [Gerber AccuMark](https://www.gerbertechnology.com/fashion-apparel/accumark/) - Industrial pattern design, grading, and marker-making system.
- [Lectra Modaris](https://www.lectra.com/en/products/modaris) - Pattern-making and 3D prototyping suite for apparel manufacturing.
- [Marvelous Designer](https://www.marvelousdesigner.com/) - Cloth simulation and 3D garment modeling tool used in games, VFX, and animation.
- [Optitex](https://optitex.com/) - Integrated 2D pattern CAD and 3D virtual prototyping software.
- [PAD System](https://www.padsystem.com/) - CAD software for pattern drafting, grading, and marker making.
- [Richpeace CAD](https://www.richpeace.com/) - Apparel and textile CAD/CAM suite.
- [Style3D](https://www.style3d.com/) - 3D apparel simulation and collaborative design platform.
- [TUKAcad / TUKA3D](https://tukatech.com/) - Pattern-making, grading, and 3D fit simulation tools.
- [Unreal Engine](https://www.unrealengine.com/) - Real-time 3D engine used for virtual fashion rendering and cloth simulation.
- [Unity](https://unity.com/) - Real-time 3D engine for AR/VR garment visualization.

## Datasets

- [DATASOURCE for fAshIon](https://github.com/aemikachow/datasource) - Index of fashion datasets used in computer vision research.
- [DeepFashion](https://mmlab.ie.cuhk.edu.hk/projects/DeepFashion.html) - Large-scale clothing dataset with attributes, landmarks, and cross-domain pairs.
- [DeepFashion2](https://github.com/switchablenorms/DeepFashion2) - Benchmark for clothes detection, pose estimation, and segmentation.
- [Dress Code](https://github.com/aimagelab/dress-code) - Multi-category high-resolution virtual try-on dataset.
- [Fashion-MNIST](https://github.com/zalandoresearch/fashion-mnist) - Zalando grayscale clothing image dataset.
- [Fashionpedia](https://fashionpedia.github.io/home/) - Ontology and dataset with fine-grained garment part segmentation and attributes.
- [GarmentCodeData](https://doi.org/10.3929/ethz-b-000690432) - Synthetic dataset of 115,000 made-to-measure 3D garments paired with sewing patterns.
- [iMaterialist Fashion](https://www.kaggle.com/c/imaterialist-fashion-2019-FGVC6) - Fine-grained fashion attribute and segmentation challenge dataset.
- [ModaNet](https://github.com/eBay/modanet) - Street fashion image dataset with polygon segmentation annotations.
- [Polyvore Outfits](https://github.com/xthan/polyvore-dataset) - Outfit compatibility dataset.
- [Simulated Garment Dataset (VTO)](https://github.com/isantesteban/vto-dataset) - 3D simulated garment dataset for virtual try-on research.

## Body Scanning, Fit & Materials

- [3DLOOK](https://3dlook.ai/) - Mobile body measurement and size recommendation SDK.
- [Adobe Substance 3D](https://www.adobe.com/products/substance3d.html) - Procedural material and textile authoring tools.
- [Bold Metrics](https://www.boldmetrics.com/) - Body measurement estimation for apparel sizing.
- [Fit Analytics](https://www.fitanalytics.com/) - Size recommendation engine for apparel retail.
- [Size Stream](https://www.sizestream.com/) - 3D body scanning hardware and measurement extraction.
- [Swatchbook](https://www.swatchbook.us/) - Digital material library and textile sourcing platform.
- [TG3D Studio](https://www.tg3ds.com/) - 3D body scanning and digital fit software.
- [Vizoo](https://www.vizoo3d.com/) - Optical scanning hardware and software for physically based fabric digitization.
- [X-Rite Pantone](https://www.xrite.com/) - Spectrophotometers and color management tools for textiles.

## Digital Fashion & Avatars

- [DressX](https://dressx.com/) - Digital garment marketplace and AR try-on platform.
- [Ready Player Me](https://readyplayer.me/) - Cross-platform 3D avatar system.
- [The Fabricant](https://www.thefabricant.com/) - Digital fashion studio producing virtual garments.
- [Zero10](https://zero10.app/) - AR clothing try-on platform.

## PLM & Supply Chain

- [Backbone](https://www.backboneplm.com/) - Cloud PLM for apparel product development.
- [Bamboo Rose](https://www.bamboorose.com/) - Sourcing and supply-chain collaboration software.
- [Centric PLM](https://www.centricsoftware.com/) - Product lifecycle management for fashion and retail.
- [PTC FlexPLM](https://www.ptc.com/en/products/flexplm) - Enterprise PLM for footwear and apparel.
- [TextileGenesis](https://textilegenesis.com/) - Supply-chain traceability platform for textiles.
- [TrusTrace](https://trustrace.com/) - Material traceability and compliance platform.

## Awesome Lists

- [Awesome 3D Human](https://github.com/3DFaceBody/awesome-3d-human) - 3D human body reconstruction papers and code.
- [Awesome Fashion AI](https://github.com/ayushidalmia/awesome-fashion-ai) - Papers, datasets, and tools for AI in fashion.
- [Awesome Fashion Compatibility Learning](https://github.com/viktor-zhou/awesome-fashion-compatibility-learning) - Outfit compatibility research resources.
- [Awesome Human Pose Estimation](https://github.com/cbsudux/awesome-human-pose-estimation) - Pose estimation papers and implementations.
- [Awesome Try-On Models](https://github.com/Zheng-Chong/Awesome-Try-On-Models) - Index of image, video, and 3D virtual try-on models.
- [Awesome Virtual Try-Off](https://github.com/rizavelioglu/awesome-virtual-try-off) - Garment reconstruction from clothed-person images.
- [Awesome Virtual Try-On](https://github.com/minar09/awesome-virtual-try-on) - Virtual try-on papers, datasets, and workshops.
- [Cool Fashion Papers](https://github.com/lzhbrian/Cool-Fashion-Papers) - Research papers and benchmarks in fashion vision.
- [Cool GenAI Fashion Papers](https://github.com/wendashi/Cool-GenAI-Fashion-Papers) - Generative AI papers focused on fashion.

## Learning Resources

- [Browzwear University](https://browzwear.com/services/browzwear-university/) - Documentation and training for VStitcher.
- [CLO Academy](https://academy.clo3d.com/) - Official training courses for CLO.
- [Marvelous Designer Learn](https://www.marvelousdesigner.com/learn) - Tutorials and manuals for cloth simulation.
- [TAPE: Tuka Academy of Pattern Engineering](https://tukatech.com/tape/) - Courses on digital pattern making and grading.
- [University of Fashion](https://www.universityoffashion.com/) - Video lessons on pattern making, draping, and CAD.

## Events & Publications

- [Global Fashion Summit](https://globalfashionsummit.com/) - Industry forum on apparel supply chains and sustainability.
- [HCI International: Digital Fashion Communication](https://digitalfashion.ch/all-events/) - Academic track on digital fashion and HCI.
- [PI Apparel / The Fashion Tech Show](https://pi.tv/events) - Conferences on 3D product creation, PLM, and apparel technology.
- [Textile ETP Events](https://www.textile-platform.eu/events) - European textile research and innovation events.
- [The Interline](https://www.theinterline.com/) - Technical publication covering apparel technology and 3D/PLM systems.

## License

[CC0](https://creativecommons.org/publicdomain/zero/1.0/)
