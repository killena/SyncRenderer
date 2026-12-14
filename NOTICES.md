# Source and attribution

The SyncRenderer contributors modified ten files relative to [MPC-HC revision 386914e](https://github.com/clsid2/mpc-hc/tree/386914ea6a48415c23fae19219ced892959c9bbb) on 14 December 2026. The patch preserves the original file notices. See the [MPC-HC authors](https://github.com/clsid2/mpc-hc/blob/386914ea6a48415c23fae19219ced892959c9bbb/docs/Authors.txt). Development included AI-assisted work.

## Technical references

- The rounded LMS-to-RGB conversion coefficients in SyncNative7B.inl were checked against [libplacebo, src/shaders/colorspace.c](https://github.com/haasn/libplacebo/blob/master/src/shaders/colorspace.c), maintained by Niklas Haas and contributors under LGPL-2.1-or-later. SyncRenderer implements the conversion in HLSL.
- The code references Direct3D, DXGI, Media Foundation and DirectShow APIs in the Windows SDK, [LAVFilters interfaces](https://github.com/clsid2/LAVFilters/tree/628caf377742d314825f53b3f9ad73443300f946/include) and [FFmpeg headers](https://github.com/clsid2/FFmpeg/tree/f67e27d31cc4da05d463d57300bc8f4358e4ef6b). Obtain the dependencies through the upstream build instructions. Their respective license terms apply.
- Dolby Vision and HDR10+ identify input metadata formats. The experimental renderer uses available mapping and level 1 data or single-window MaxSCL statistics. Output is HDR10. No certification, endorsement, trademark permission or third-party patent clearance is claimed.

## Modified files

- `src/filters/renderer/VideoRenderers/IPinHook.cpp`
- `src/filters/renderer/VideoRenderers/IPinHook.h`
- `src/filters/renderer/VideoRenderers/SyncNative7B.inl`
- `src/filters/renderer/VideoRenderers/SyncRenderer.cpp`
- `src/filters/renderer/VideoRenderers/SyncRenderer.h`
- `src/mpc-hc/FGFilterLAV.cpp`
- `src/mpc-hc/MainFrm.cpp`
- `src/mpc-hc/SelectVideo.cpp`
- `src/mpc-hc/mpc-hc.vcxproj`
- `src/mpc-hc/mplayerc.cpp`
