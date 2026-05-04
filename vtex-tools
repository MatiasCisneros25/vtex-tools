(() => {
  const PANEL_ID = "vtex-page-auditor-panel";
  const STYLE_ID = "vtex-page-auditor-style";

  document.getElementById(PANEL_ID)?.remove();
  document.getElementById(STYLE_ID)?.remove();

  const $ = (selector, root = document) => root.querySelector(selector);
  const $$ = (selector, root = document) =>
    Array.from(root.querySelectorAll(selector));

  const esc = (str) =>
    String(str ?? "")
      .replaceAll("&", "&amp;")
      .replaceAll("<", "&lt;")
      .replaceAll(">", "&gt;")
      .replaceAll('"', "&quot;");

  const short = (value, max = 180) => {
    const text = String(value ?? "").trim();
    return text.length > max ? text.slice(0, max) + "..." : text;
  };

  const uniq = (arr) => Array.from(new Set(arr.filter(Boolean)));

  const getMeta = (name) =>
    $(`meta[name="${name}"]`)?.getAttribute("content") ||
    $(`meta[property="${name}"]`)?.getAttribute("content") ||
    "";

  const getAllMeta = (prefix) =>
    $$(`meta[property^="${prefix}"], meta[name^="${prefix}"]`).map((m) => ({
      key: m.getAttribute("property") || m.getAttribute("name"),
      value: m.getAttribute("content") || "",
    }));

  const scripts = $$("script[src]").map((s) => s.src);
  const scriptInlineTexts = $$("script:not([src])").map(
    (s) => s.textContent || "",
  );
  const links = $$("a");
  const images = $$("img");
  const buttons = $$("button");

  const title = document.title || "";
  const description = getMeta("description");
  const canonical = $('link[rel="canonical"]')?.href || "";
  const robots = getMeta("robots");
  const h1 = $$("h1")
    .map((e) => e.innerText.trim())
    .filter(Boolean);
  const h2 = $$("h2")
    .map((e) => e.innerText.trim())
    .filter(Boolean);
  const h3 = $$("h3")
    .map((e) => e.innerText.trim())
    .filter(Boolean);

  const hasScript = (terms) =>
    scripts.some((src) =>
      terms.some((term) => src.toLowerCase().includes(term.toLowerCase())),
    );

  const hasInline = (terms) =>
    scriptInlineTexts.some((txt) =>
      terms.some((term) => txt.toLowerCase().includes(term.toLowerCase())),
    );

  const hasGlobal = (keys) =>
    keys.some((key) => typeof window[key] !== "undefined");

  const pageType = (() => {
    const path = location.pathname.toLowerCase();
    if (path === "/" || path === "") return "Home";
    if (path.endsWith("/p") || path.includes("/p/")) return "PDP";
    if (location.search.includes("map=ft") || location.search.includes("_q="))
      return "Búsqueda";
    if ($(".vtex-search-result-3-x-gallery") || path.split("/").length > 1)
      return "PLP / Landing";
    return "No identificado";
  })();

  const tools = [
    {
      name: "VTEX",
      detected:
        hasScript(["vtex", "myvtex", "vtexassets", "vteximg"]) ||
        hasGlobal(["__RUNTIME__", "__RENDER_8_RUNTIME__"]),
    },
    {
      name: "Synerise",
      detected:
        hasScript(["synerise", "snrs", "web.snrbox.com"]) ||
        hasInline(["synerise", "snrs", "campaignId", "recommendationId"]) ||
        hasGlobal(["SR", "Synerise", "snrs", "SNRS"]),
    },
    {
      name: "Google Tag Manager",
      detected:
        hasScript(["googletagmanager.com/gtm.js"]) || hasGlobal(["dataLayer"]),
    },
    {
      name: "Google Analytics / GA4",
      detected:
        hasScript(["google-analytics.com", "gtag/js"]) ||
        hasGlobal(["gtag", "ga"]),
    },
    {
      name: "Meta Pixel",
      detected:
        hasScript(["connect.facebook.net", "fbevents.js"]) ||
        hasGlobal(["fbq"]),
    },
    {
      name: "Google Ads / Floodlight",
      detected: hasScript([
        "doubleclick.net",
        "googleadservices.com",
        "ads.google.com",
      ]),
    },
    {
      name: "Microsoft Clarity",
      detected: hasScript(["clarity.ms"]) || hasGlobal(["clarity"]),
    },
    {
      name: "Hotjar",
      detected:
        hasScript(["hotjar.com", "static.hotjar.com"]) || hasGlobal(["hj"]),
    },
  ];

  const imagesWithoutAlt = images.filter(
    (img) => !img.getAttribute("alt")?.trim(),
  );
  const linksWithoutText = links.filter(
    (a) => !a.innerText.trim() && !a.getAttribute("aria-label"),
  );
  const buttonsWithoutText = buttons.filter(
    (b) => !b.innerText.trim() && !b.getAttribute("aria-label"),
  );

  const parseJsonLd = () => {
    const blocks = [];
    $$('script[type="application/ld+json"]').forEach((s, index) => {
      try {
        const parsed = JSON.parse(s.textContent.trim());
        const items = Array.isArray(parsed) ? parsed : [parsed];
        items.forEach((item) => {
          const graph = Array.isArray(item?.["@graph"])
            ? item["@graph"]
            : [item];
          graph.forEach((g) => {
            blocks.push({
              index: index + 1,
              type: Array.isArray(g?.["@type"])
                ? g["@type"].join(", ")
                : g?.["@type"] || "Sin @type",
              name:
                g?.name || g?.headline || g?.itemListElement?.[0]?.name || "",
            });
          });
        });
      } catch (e) {
        blocks.push({
          index: index + 1,
          type: "JSON-LD inválido",
          name: e.message,
        });
      }
    });
    return blocks;
  };

  const jsonLdBlocks = parseJsonLd();
  const schemaTypes = jsonLdBlocks.map((b) => b.type);

  const detectPdpData = () => {
    const runtime = window.__RUNTIME__ || {};
    const productName =
      $("h1")?.innerText?.trim() ||
      $('[class*="productName"]')?.innerText?.trim() ||
      $('[data-testid*="product"]')?.innerText?.trim() ||
      getMeta("og:title") ||
      "";

    const breadcrumb = $$('nav a, [class*="breadcrumb"] a')
      .map((a) => a.innerText.trim())
      .filter(Boolean);

    const visiblePrice = uniq(
      $$("body *")
        .filter((el) => el.children.length === 0)
        .map((el) => el.innerText?.trim())
        .filter((txt) => /^\$\s?[0-9.,]+/.test(txt || "")),
    ).slice(0, 5);

    const skuCandidates = uniq([
      location.pathname.match(/-([a-z0-9]{3,})-000\/p/i)?.[1],
      ...$$('[class*="sku"], [data-sku], [data-sku-id]')
        .map(
          (el) =>
            el.getAttribute("data-sku") ||
            el.getAttribute("data-sku-id") ||
            el.innerText?.trim(),
        )
        .filter(Boolean),
    ]).slice(0, 10);

    return {
      productName,
      breadcrumb,
      visiblePrice,
      skuCandidates,
      account:
        runtime.account || runtime.accountName || runtime.workspace || "",
      workspace: runtime.workspace || "",
      binding: runtime.binding?.id || runtime.bindingId || "",
    };
  };

  const pdpData = detectPdpData();

  const extractSyneriseData = () => {
    const selectors = [
      '[id*="snrs" i]',
      '[class*="snrs" i]',
      '[data-*="snrs" i]',
      '[id*="synerise" i]',
      '[class*="synerise" i]',
      "[data-campaign-id]",
      "[data-campaignid]",
      "[data-campaign]",
      "[data-recommendation-id]",
      "[data-recommendationid]",
      "[data-slot-id]",
      "[data-variant-id]",
    ];

    const elements = uniq(
      selectors.flatMap((sel) => {
        try {
          return $$(sel);
        } catch (e) {
          return [];
        }
      }),
    );

    const html = document.documentElement.innerHTML;
    const storageEntries = [];

    const scanStorage = (storage, name) => {
      try {
        for (let i = 0; i < storage.length; i++) {
          const key = storage.key(i);
          const value = storage.getItem(key) || "";
          if (
            /snrs|synerise|campaign|recommend|control|abtest|variant|client/i.test(
              key + " " + value,
            )
          ) {
            storageEntries.push({
              storage: name,
              key,
              value: short(value, 250),
            });
          }
        }
      } catch (e) {}
    };

    scanStorage(localStorage, "localStorage");
    scanStorage(sessionStorage, "sessionStorage");

    const cookieMatches = document.cookie
      .split(";")
      .map((c) => c.trim())
      .filter((c) =>
        /snrs|synerise|campaign|recommend|control|abtest|variant/i.test(c),
      )
      .map((c) => short(c, 250));

    const regexFind = (label, regex) => {
      const results = [];
      let match;
      while ((match = regex.exec(html)) && results.length < 30)
        results.push(match[1] || match[2] || match[0]);
      return { label, results: uniq(results) };
    };

    const extracted = [
      regexFind("campaignId", /campaignId["'\s:=]+([a-zA-Z0-9_-]+)/g),
      regexFind("campaign_id", /campaign_id["'\s:=]+([a-zA-Z0-9_-]+)/g),
      regexFind("data-campaign-id", /data-campaign-id=["']([^"']+)/g),
      regexFind(
        "recommendationId",
        /recommendationId["'\s:=]+([a-zA-Z0-9_-]+)/g,
      ),
      regexFind(
        "recommendation_id",
        /recommendation_id["'\s:=]+([a-zA-Z0-9_-]+)/g,
      ),
      regexFind(
        "data-recommendation-id",
        /data-recommendation-id=["']([^"']+)/g,
      ),
      regexFind("slotId", /slotId["'\s:=]+([a-zA-Z0-9_-]+)/g),
      regexFind("variantId", /variantId["'\s:=]+([a-zA-Z0-9_-]+)/g),
      regexFind("uuid", /uuid["'\s:=]+([a-zA-Z0-9_-]+)/g),
      regexFind(
        "controlGroup",
        /(controlGroup|control_group|isControlGroup)["'\s:=]+([a-zA-Z0-9_-]+)/g,
      ),
      regexFind(
        "abTest/variant",
        /(abTest|ab_test|variant|variantId)["'\s:=]+([a-zA-Z0-9_-]+)/g,
      ),
    ];

    const recommendationContainers = elements.filter((el) => {
      const txt = (
        el.id +
        " " +
        el.className +
        " " +
        Array.from(el.attributes || [])
          .map((a) => `${a.name}=${a.value}`)
          .join(" ")
      ).toLowerCase();
      return /recommend|campaign|snrs|synerise|slot/.test(txt);
    });

    const recommendationTitles = uniq(
      recommendationContainers
        .flatMap((el) =>
          $$('h2,h3,h4,[class*="title" i]', el).map((x) => x.innerText.trim()),
        )
        .filter(Boolean),
    ).slice(0, 20);

    const productCards = recommendationContainers.reduce((acc, el) => {
      const cards = $$(
        'a[href*="/p"], [class*="product" i], [class*="shelf" i]',
        el,
      ).length;
      return acc + cards;
    }, 0);

    const syneriseScripts = scripts.filter((src) =>
      /synerise|snrs|snrbox/i.test(src),
    );

    return {
      detected: tools.find((t) => t.name === "Synerise")?.detected || false,
      syneriseScripts,
      elements,
      recommendationContainers,
      recommendationTitles,
      productCards,
      storageEntries,
      cookieMatches,
      extracted,
    };
  };

  const synerise = extractSyneriseData();

  const warnings = [];

  if (!title) warnings.push("Falta title.");
  if (title.length > 65) warnings.push("Title posiblemente largo.");
  if (!description) warnings.push("Falta meta description.");
  if (description.length > 160)
    warnings.push("Meta description posiblemente larga.");
  if (!canonical) warnings.push("Falta canonical.");
  if (h1.length === 0) warnings.push("Falta H1.");
  if (h1.length > 1) warnings.push("Hay más de un H1.");
  if (imagesWithoutAlt.length > 0)
    warnings.push(`Hay ${imagesWithoutAlt.length} imágenes sin ALT.`);
  if (linksWithoutText.length > 0)
    warnings.push(`Hay ${linksWithoutText.length} links sin texto accesible.`);
  if (buttonsWithoutText.length > 0)
    warnings.push(
      `Hay ${buttonsWithoutText.length} botones sin texto accesible.`,
    );
  if (pageType === "PDP" && !schemaTypes.some((t) => /product/i.test(t)))
    warnings.push("PDP sin Schema Product detectado.");
  if (
    tools.find((t) => t.name === "Synerise")?.detected &&
    synerise.recommendationContainers.length === 0
  )
    warnings.push(
      "Synerise detectado, pero sin contenedores/recomendaciones visibles.",
    );

  const domains = {};
  scripts.forEach((src) => {
    try {
      const host = new URL(src).hostname;
      domains[host] = (domains[host] || 0) + 1;
    } catch (e) {}
  });

  const statusBadge = (ok) =>
    `<span class="vpa-badge ${ok ? "ok" : "bad"}">${ok ? "OK" : "Revisar"}</span>`;

  const row = (label, value, ok = true) => `
    <div class="vpa-row">
      <div class="vpa-label">${esc(label)}</div>
      <div class="vpa-value">${value || "<em>No detectado</em>"}</div>
      ${statusBadge(ok)}
    </div>
  `;

  const section = (title, content, open = true) => `
    <details ${open ? "open" : ""} class="vpa-section">
      <summary>${esc(title)}</summary>
      <div class="vpa-section-body">${content}</div>
    </details>
  `;

  const listHtml = (items, empty = "No detectado") => `
    <ul class="vpa-list">
      ${items?.length ? items.map((i) => `<li>${esc(i)}</li>`).join("") : `<li>${esc(empty)}</li>`}
    </ul>
  `;

  const syneriseExtractHtml =
    synerise.extracted
      .filter((item) => item.results.length)
      .map((item) => row(item.label, listHtml(item.results), true))
      .join("") ||
    row("IDs detectados", "No se detectaron IDs expuestos en el HTML.", false);

  const storageHtml = synerise.storageEntries.length
    ? `<ul class="vpa-list">${synerise.storageEntries
        .slice(0, 20)
        .map(
          (e) =>
            `<li><strong>${esc(e.storage)}</strong> · ${esc(e.key)}: ${esc(e.value)}</li>`,
        )
        .join("")}</ul>`
    : "<em>No se detectaron datos relevantes en storage.</em>";

  const reportText = [
    "AUDITORÍA RÁPIDA DE PÁGINA",
    `URL: ${location.href}`,
    `Tipo de página: ${pageType}`,
    "",
    `Title: ${title}`,
    `Title length: ${title.length}`,
    `Meta description: ${description}`,
    `Description length: ${description.length}`,
    `Canonical: ${canonical}`,
    `Robots: ${robots}`,
    "",
    `H1: ${h1.join(" | ") || "No detectado"}`,
    `Cantidad H1: ${h1.length}`,
    `Cantidad H2: ${h2.length}`,
    `Cantidad H3: ${h3.length}`,
    "",
    "Herramientas detectadas:",
    ...tools.map((t) => `- ${t.name}: ${t.detected ? "Sí" : "No"}`),
    "",
    "Synerise:",
    `- Detectado: ${synerise.detected ? "Sí" : "No"}`,
    `- Scripts Synerise: ${synerise.syneriseScripts.length}`,
    `- Contenedores/recomendaciones: ${synerise.recommendationContainers.length}`,
    `- Productos/cards estimados en contenedores: ${synerise.productCards}`,
    `- Títulos detectados: ${synerise.recommendationTitles.join(" | ") || "No detectado"}`,
    ...synerise.extracted.flatMap((item) =>
      item.results.length
        ? [`- ${item.label}: ${item.results.join(", ")}`]
        : [],
    ),
    "",
    "PDP / eCommerce:",
    `- Producto: ${pdpData.productName}`,
    `- Breadcrumb: ${pdpData.breadcrumb.join(" > ")}`,
    `- SKU candidatos: ${pdpData.skuCandidates.join(", ")}`,
    `- Precios visibles: ${pdpData.visiblePrice.join(" | ")}`,
    "",
    `Scripts totales: ${scripts.length}`,
    `Imágenes totales: ${images.length}`,
    `Imágenes sin ALT: ${imagesWithoutAlt.length}`,
    `Links sin texto accesible: ${linksWithoutText.length}`,
    `Botones sin texto accesible: ${buttonsWithoutText.length}`,
    "",
    "Schema:",
    ...jsonLdBlocks.map((b) => `- ${b.type}${b.name ? ": " + b.name : ""}`),
    "",
    "Alertas:",
    ...(warnings.length
      ? warnings.map((w) => `- ${w}`)
      : ["Sin alertas principales."]),
  ].join("\n");

  const style = document.createElement("style");
  style.id = STYLE_ID;
  style.textContent = `
    #${PANEL_ID} {
      position: fixed;
      top: 20px;
      right: 20px;
      width: 460px;
      max-height: 88vh;
      overflow: auto;
      z-index: 999999999;
      background: #ffffff;
      color: #1f2937;
      border: 1px solid #e5e7eb;
      border-radius: 16px;
      box-shadow: 0 24px 70px rgba(0,0,0,.24);
      font-family: Arial, Helvetica, sans-serif;
      font-size: 13px;
    }
    #${PANEL_ID} * { box-sizing: border-box; }
    .vpa-header {
      position: sticky;
      top: 0;
      background: #111827;
      color: white;
      padding: 14px 16px;
      border-radius: 16px 16px 0 0;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      z-index: 2;
    }
    .vpa-title { font-size: 15px; font-weight: 700; line-height: 1.2; }
    .vpa-subtitle { font-size: 11px; opacity: .8; margin-top: 3px; }
    .vpa-close {
      border: 0;
      background: rgba(255,255,255,.12);
      color: white;
      border-radius: 10px;
      cursor: pointer;
      width: 32px;
      height: 32px;
      font-size: 18px;
    }
    .vpa-content { padding: 14px; }
    .vpa-summary {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 8px;
      margin-bottom: 12px;
    }
    .vpa-card {
      background: #f9fafb;
      border: 1px solid #e5e7eb;
      border-radius: 12px;
      padding: 10px;
    }
    .vpa-card strong { display: block; font-size: 18px; margin-bottom: 2px; }
    .vpa-card span { font-size: 11px; color: #6b7280; }
    .vpa-section {
      border: 1px solid #e5e7eb;
      border-radius: 12px;
      margin-bottom: 10px;
      overflow: hidden;
      background: white;
    }
    .vpa-section summary {
      cursor: pointer;
      padding: 11px 12px;
      font-weight: 700;
      background: #f3f4f6;
    }
    .vpa-section-body { padding: 10px 12px; }
    .vpa-row {
      display: grid;
      grid-template-columns: 125px 1fr auto;
      gap: 8px;
      padding: 8px 0;
      border-bottom: 1px solid #f3f4f6;
      align-items: start;
    }
    .vpa-row:last-child { border-bottom: 0; }
    .vpa-label { font-weight: 700; color: #374151; }
    .vpa-value { color: #111827; word-break: break-word; line-height: 1.35; }
    .vpa-value em { color: #9ca3af; font-style: normal; }
    .vpa-badge {
      border-radius: 999px;
      padding: 3px 7px;
      font-size: 10px;
      font-weight: 700;
      white-space: nowrap;
    }
    .vpa-badge.ok { background: #dcfce7; color: #166534; }
    .vpa-badge.bad { background: #fee2e2; color: #991b1b; }
    .vpa-list { margin: 0; padding-left: 18px; line-height: 1.45; }
    .vpa-tools {
      display: grid;
      grid-template-columns: 1fr auto;
      gap: 8px;
      align-items: center;
      padding: 7px 0;
      border-bottom: 1px solid #f3f4f6;
    }
    .vpa-tools:last-child { border-bottom: 0; }
    .vpa-actions { display: flex; gap: 8px; padding: 0 14px 14px; }
    .vpa-button {
      flex: 1;
      border: 0;
      border-radius: 12px;
      padding: 10px 12px;
      background: #111827;
      color: white;
      font-weight: 700;
      cursor: pointer;
    }
    .vpa-button.secondary { background: #e5e7eb; color: #111827; }
    .vpa-small { color: #6b7280; font-size: 11px; line-height: 1.35; }
  `;

  const panel = document.createElement("div");
  panel.id = PANEL_ID;

  panel.innerHTML = `
    <div class="vpa-header">
      <div>
        <div class="vpa-title">Auditor SEO + Tracking + VTEX V2</div>
        <div class="vpa-subtitle">${esc(location.hostname)} · ${esc(pageType)}</div>
      </div>
      <button class="vpa-close" title="Cerrar">×</button>
    </div>

    <div class="vpa-content">
      <div class="vpa-summary">
        <div class="vpa-card"><strong>${warnings.length}</strong><span>Alertas</span></div>
        <div class="vpa-card"><strong>${tools.filter((t) => t.detected).length}</strong><span>Herramientas detectadas</span></div>
        <div class="vpa-card"><strong>${synerise.recommendationContainers.length}</strong><span>Módulos Synerise estimados</span></div>
        <div class="vpa-card"><strong>${jsonLdBlocks.length}</strong><span>Schema / JSON-LD</span></div>
      </div>

      ${section(
        "Resumen",
        `
        ${row("URL", esc(location.href))}
        ${row("Tipo", esc(pageType))}
        ${row("Dominio", esc(location.hostname))}
        ${row("Path", esc(location.pathname))}
      `,
      )}

      ${section(
        "SEO básico",
        `
        ${row("Title", esc(title) + `<div class="vpa-small">${title.length} caracteres</div>`, !!title && title.length <= 65)}
        ${row("Description", esc(description) + `<div class="vpa-small">${description.length} caracteres</div>`, !!description && description.length <= 160)}
        ${row("Canonical", esc(canonical), !!canonical)}
        ${row("Robots", esc(robots || "No declarado"), true)}
        ${row("H1", esc(h1.join(" | ")), h1.length === 1)}
        ${row("H2", h2.length, true)}
        ${row("H3", h3.length, true)}
        ${row("Idioma", esc(document.documentElement.lang || ""), !!document.documentElement.lang)}
      `,
      )}

      ${section(
        "Synerise",
        `
        ${row("Detectado", synerise.detected ? "Sí" : "No", synerise.detected)}
        ${row("Scripts", synerise.syneriseScripts.length, synerise.syneriseScripts.length > 0)}
        ${row("Contenedores", synerise.recommendationContainers.length, true)}
        ${row("Cards estimadas", synerise.productCards, true)}
        ${row("Títulos", listHtml(synerise.recommendationTitles), true)}
        ${syneriseExtractHtml}
        ${row("Storage", storageHtml, true)}
        ${row("Cookies", listHtml(synerise.cookieMatches), true)}
      `,
      )}

      ${section(
        "PDP / eCommerce",
        `
        ${row("Producto", esc(pdpData.productName), !!pdpData.productName)}
        ${row("Breadcrumb", esc(pdpData.breadcrumb.join(" > ")), pdpData.breadcrumb.length > 0)}
        ${row("SKU candidatos", listHtml(pdpData.skuCandidates), true)}
        ${row("Precios visibles", listHtml(pdpData.visiblePrice), true)}
        ${row("VTEX account", esc(pdpData.account), true)}
        ${row("Workspace", esc(pdpData.workspace), true)}
        ${row("Binding", esc(pdpData.binding), true)}
      `,
      )}

      ${section(
        "Schema / Datos estructurados",
        `
        ${row("JSON-LD", jsonLdBlocks.length, jsonLdBlocks.length > 0)}
        ${row("Product", schemaTypes.some((t) => /product/i.test(t)) ? "Sí" : "No", pageType !== "PDP" || schemaTypes.some((t) => /product/i.test(t)))}
        ${row("BreadcrumbList", schemaTypes.some((t) => /breadcrumb/i.test(t)) ? "Sí" : "No", true)}
        ${row("Tipos", listHtml(jsonLdBlocks.map((b) => `${b.type}${b.name ? " · " + b.name : ""}`)), jsonLdBlocks.length > 0)}
      `,
      )}

      ${section(
        "Open Graph / Twitter",
        `
        ${row("OG tags", getAllMeta("og:").length, getAllMeta("og:").length > 0)}
        ${row("Twitter tags", getAllMeta("twitter:").length, true)}
        ${row("og:title", esc(getMeta("og:title")), !!getMeta("og:title"))}
        ${row("og:description", esc(getMeta("og:description")), !!getMeta("og:description"))}
        ${row("og:image", esc(getMeta("og:image")), !!getMeta("og:image"))}
      `,
        false,
      )}

      ${section(
        "Tracking y herramientas",
        `
        ${tools
          .map(
            (t) => `
          <div class="vpa-tools">
            <span>${esc(t.name)}</span>
            ${statusBadge(t.detected)}
          </div>
        `,
          )
          .join("")}
      `,
        false,
      )}

      ${section(
        "Accesibilidad básica",
        `
        ${row("Imágenes", images.length, true)}
        ${row("Sin ALT", imagesWithoutAlt.length, imagesWithoutAlt.length === 0)}
        ${row("Links", links.length, true)}
        ${row("Links sin texto", linksWithoutText.length, linksWithoutText.length === 0)}
        ${row("Botones", buttons.length, true)}
        ${row("Botones sin texto", buttonsWithoutText.length, buttonsWithoutText.length === 0)}
        ${row("Iframes", $$("iframe").length, true)}
        ${row("Formularios", $$("form").length, true)}
      `,
        false,
      )}

      ${section(
        "Scripts externos",
        `
        <ul class="vpa-list">
          ${
            Object.entries(domains)
              .sort((a, b) => b[1] - a[1])
              .map(([domain, count]) => `<li>${esc(domain)}: ${count}</li>`)
              .join("") || "<li>No detectado</li>"
          }
        </ul>
      `,
        false,
      )}

      ${section(
        "Alertas",
        `
        <ul class="vpa-list">
          ${warnings.length ? warnings.map((w) => `<li>${esc(w)}</li>`).join("") : "<li>Sin alertas principales.</li>"}
        </ul>
      `,
      )}
    </div>

    <div class="vpa-actions">
      <button class="vpa-button" id="vpa-copy-report">Copiar reporte</button>
      <button class="vpa-button secondary" id="vpa-refresh">Actualizar</button>
    </div>
  `;

  document.head.appendChild(style);
  document.body.appendChild(panel);

  panel.querySelector(".vpa-close").addEventListener("click", () => {
    panel.remove();
    style.remove();
  });

  panel.querySelector("#vpa-refresh").addEventListener("click", () => {
    panel.remove();
    style.remove();
    const script = document.createElement("script");
    script.textContent = `(${arguments.callee?.toString?.() || (() => {}).toString()})();`;
    alert(
      "Para actualizar con la última versión del archivo, volvé a ejecutar el marcador.",
    );
  });

  panel
    .querySelector("#vpa-copy-report")
    .addEventListener("click", async () => {
      try {
        await navigator.clipboard.writeText(reportText);
        panel.querySelector("#vpa-copy-report").innerText = "Reporte copiado";
        setTimeout(() => {
          panel.querySelector("#vpa-copy-report").innerText = "Copiar reporte";
        }, 1800);
      } catch (e) {
        alert(reportText);
      }
    });
})();
