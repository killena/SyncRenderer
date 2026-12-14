# SyncRenderer — HDR10 and 10-bit SDR for MPC-HC

**Independent source modification for MPC-HC on Windows x64 · 14 December 2026**

SyncRenderer contributors modified the MPC-HC video renderer, decoder integration, file selection and build configuration. The player selects a rendering path for each local file and supports compatible 10-bit SDR inputs. For compatible PQ sources it can use decoded dynamic metadata to produce HDR10 output. See [NOTICES.md](NOTICES.md) for implementation references and limitations.

## Motion smoothness and frame synchronization

This independent GothSync / Sync Renderer modification aims to preserve the original frame scheduling and cinematic motion while adding modern HDR10 presentation through Direct3D 11 and DXGI. It does not generate interpolated frames. Compatibility and objective frame-pacing equivalence require further testing.

Project website (once GitHub Pages is enabled): https://killena.github.io/SyncRenderer/

## License

The SyncRenderer changes and supplied configuration are distributed under the GNU General Public License, version 3 or any later version, without warranty. Upstream copyright and license notices remain in effect. See [COPYING.txt](COPYING.txt) for the complete GPL version 3 terms.

## Build

Apply the patch to [MPC-HC](https://github.com/clsid2/mpc-hc) at the pinned revision.

    git clone https://github.com/clsid2/mpc-hc.git
    cd mpc-hc
    git checkout 386914ea6a48415c23fae19219ced892959c9bbb
    git submodule update --init --recursive
    git apply ../SyncRenderer.patch

Follow the upstream compilation guide for Release x64 with MSVC v143. Build LAVFilters first to generate the FFmpeg headers. The selector uses avformat-lav-63.dll and avutil-lav-61.dll. Place the supplied portable configuration beside mpc-hc64.exe in a separate player directory with LAVFilters64.

The renderer writes diagnostic logs under the Windows temporary directory. Keep playback history, playlists, local binaries and logs out of public commits.

