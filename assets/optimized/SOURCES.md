# Lightweight looping profile assets

The active -loop assets preserve continuous animation. The full-density twenty-column Chinese rain is cached into two PNG textures and moved as two image layers instead of hundreds of separate glyph elements. The original portrait clipping and supplied artwork are preserved. The desktop portrait is approximately its previous 280 px size and scales down on narrow screens.

The ASCII banner uses one cached bitmap and a simple opacity loop. Each circuit panel uses one moving signal rather than two. Native paragraphs remain regular-weight, selectable and responsive. GitHub controls their font size and removes custom font-size overrides.

LOOPING-PERFORMANCE.json measures the current unique light-theme referenced assets, including embedded images, excluding GitHub page resources and HTTP compression. PERFORMANCE.json describes the earlier finite-motion version and is historical. These measurements do not promise a universal frame rate. Reduced-motion CSS rules are retained in the SVGs.

Font and artwork sources and licenses remain in ../batman-text/FONT-SOURCE.md, ../batman-text/NotoSansSC-OFL.txt, ../batman-logo/SOURCES.md and ../pixel-icons/SOURCES.md.

Featured projects are centered with 128 px logos. The Live Site image label uses black in light mode and white in dark mode. The source includes standard new-tab attributes, but GitHub removes target and rel settings during README sanitization; it cannot enforce a new tab. Native body text inherits GitHub theme colors.
