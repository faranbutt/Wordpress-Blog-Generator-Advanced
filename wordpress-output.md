# 📁 PROJECT EXPORT FOR LLMs

## 📊 Project Information

- **Project Name**: `wordpress`
- **Generated On**: 2026-04-29 15:00:41 (Asia/Karachi / GMT+05:00)
- **Total Files Processed**: 4
- **Export Tool**: Easy Whole Project to Single Text File for LLMs v1.1.0
- **Tool Author**: Jota / José Guilherme Pandolfi

### ⚙️ Export Configuration

| Setting | Value |
|---------|-------|
| Language | `en` |
| Max File Size | `1 MB` |
| Include Hidden Files | `false` |
| Output Format | `both` |

## 🌳 Project Structure

```
├── 📁 assets/
│   ├── 📄 form.png (30.93 KB)
│   └── 📄 image.png (84.95 KB)
├── 📁 workflows/
│   └── 📄 Wordpress Advance Blogging Agent.json (29.99 KB)
└── 📄 README.md (272 B)
```

## 📑 Table of Contents

**Project Files:**

- [📄 workflows/Wordpress Advance Blogging Agent.json](#📄-workflows-wordpress-advance-blogging-agent-json)
- [📄 README.md](#📄-readme-md)

---

## 📈 Project Statistics

| Metric | Count |
|--------|-------|
| Total Files | 4 |
| Total Directories | 2 |
| Text Files | 2 |
| Binary Files | 2 |
| Total Size | 146.13 KB |

### 📄 File Types Distribution

| Extension | Count |
|-----------|-------|
| `.png` | 2 |
| `.json` | 1 |
| `.md` | 1 |

## 💻 File Code Contents

## 🚫 Binary/Excluded Files

The following files were not included in the text content:

- `assets/form.png`
- `assets/image.png`

### <a id="📄-workflows-wordpress-advance-blogging-agent-json"></a>📄 `workflows/Wordpress Advance Blogging Agent.json`

**File Info:**
- **Size**: 29.99 KB
- **Extension**: `.json`
- **Language**: `json`
- **Location**: `workflows/Wordpress Advance Blogging Agent.json`
- **Relative Path**: `workflows`
- **Created**: 2026-04-29 14:48:01 (Asia/Karachi / GMT+05:00)
- **Modified**: 2026-04-29 15:00:40 (Asia/Karachi / GMT+05:00)
- **MD5**: `1b677a2bcab839f1e7fea873bc00d370`
- **SHA256**: `6df8b0a559284f2e576b3eb97b33185efe5c6b2f8c81cb45c44f7d16b9704f63`
- **Encoding**: ASCII

**File code content:**

```json
{
  "name": "Wordpress Advance Blogging Agent",
  "nodes": [
    {
      "parameters": {
        "formTitle": "AI SEO Blog Generator Pro",
        "formDescription": "Generate fully optimized blog posts with automatic internal/external linking and advanced SEO.",
        "formFields": {
          "values": [
            {
              "fieldLabel": "Topic",
              "placeholder": "e.g. Corporation Tax deadlines 2025"
            },
            {
              "fieldLabel": "Category",
              "fieldType": "dropdown",
              "fieldOptions": {
                "values": [
                  {
                    "option": "Accountants"
                  },
                  {
                    "option": "Bookkeeping"
                  },
                  {
                    "option": "Bookkeeping Services"
                  },
                  {
                    "option": "Corporation Tax"
                  },
                  {
                    "option": "Self Assessment Tax"
                  },
                  {
                    "option": "Tax"
                  },
                  {
                    "option": "VAT"
                  }
                ]
              }
            },
            {
              "fieldLabel": "Target Word Count",
              "fieldType": "number",
              "placeholder": "2000"
            },
            {
              "fieldLabel": "Tone",
              "fieldType": "dropdown",
              "fieldOptions": {
                "values": [
                  {
                    "option": "Professional"
                  },
                  {
                    "option": "Friendly"
                  },
                  {
                    "option": "Technical"
                  }
                ]
              }
            }
          ]
        },
        "options": {}
      },
      "type": "n8n-nodes-base.formTrigger",
      "typeVersion": 2.5,
      "position": [
        -288,
        112
      ],
      "id": "0d5a591a-0850-45a4-b55b-f91069ace71e",
      "name": "Form Trigger",
      "webhookId": "b8dc2f52-2ab2-45b5-aa58-8bfe651e8873"
    },
    {
      "parameters": {
        "url": "https://directassistaccountants.co.uk/sitemap.xml",
        "options": {
          "timeout": 10000
        }
      },
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [
        0,
        0
      ],
      "id": "bba3a225-22cd-4f2f-a2ba-aa134d0016bf",
      "name": "Fetch Sitemap (Internal Links)"
    },
    {
      "parameters": {
        "url": "=https://s.jina.ai/{{ encodeURIComponent($json.topic + ' UK accounting HMRC 2025') }}",
        "sendHeaders": true,
        "headerParameters": {
          "parameters": [
            {
              "name": "Accept",
              "value": "application/json"
            },
            {
              "name": "X-Return-Format",
              "value": "json"
            },
            {
              "name": "Authorization",
              "value": "Bearer "
            }
          ]
        },
        "options": {
          "timeout": 30000
        }
      },
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [
        0,
        208
      ],
      "id": "51249cb4-7c31-42c9-bb62-b2e0e2bee45d",
      "name": "Research: Topic + UK Accounting"
    },
    {
      "parameters": {
        "url": "=https://s.jina.ai/{{ encodeURIComponent($json.topic + ' HMRC guidance GOV.UK official') }}",
        "sendHeaders": true,
        "headerParameters": {
          "parameters": [
            {
              "name": "Accept",
              "value": "application/json"
            },
            {
              "name": "X-Return-Format",
              "value": "json"
            },
            {
              "name": "Authorization",
              "value": "Bearer jina_"
            }
          ]
        },
        "options": {
          "timeout": 30000
        }
      },
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [
        0,
        400
      ],
      "id": "9c5de865-a325-414e-a7eb-b9dac7a20e18",
      "name": "Research: HMRC Official Sources"
    },
    {
      "parameters": {
        "jsCode": "// ============================================================\n// LINK INTELLIGENCE ENGINE\n// Extracts internal pages + authoritative external sources\n// ============================================================\n\nconst formData = $('Form Trigger').first().json;\nconst topic = formData.Topic || formData.topic || 'accounting';\nconst category = formData.Category || 'Tax';\nconst wordCount = parseInt(formData['Target Word Count']) || 2000;\nconst tone = formData.Tone || 'Professional';\n\n// ---- Parse Sitemap for Internal Links ----\nlet internalPages = [];\ntry {\n  const sitemap = $('Fetch Sitemap (Internal Links)').first().json;\n  const urlMatches = sitemap.data.match(/<loc>(.*?)<\\/loc>/g) || [];\n  internalPages = urlMatches\n    .map(u => u.replace(/<\\/?loc>/g, ''))\n    .filter(u => \n      u.includes('/blog/') || \n      u.includes('/tax') || \n      u.includes('/vat') || \n      u.includes('/accounting')\n    )\n    .slice(0, 15);\n} catch(e) {\n  internalPages = [];\n}\n\n// ---- Merge Research Data ----\nlet research1 = [];\nlet research2 = [];\n\ntry {\n  const raw1 = $('Research: Topic + UK Accounting').first().json;\n  research1 = Array.isArray(raw1.data) ? raw1.data : [];\n} catch(e) {}\n\ntry {\n  const raw2 = $('Research: HMRC Official Sources').first().json;\n  research2 = Array.isArray(raw2.data) ? raw2.data : [];\n} catch(e) {}\n\nconst allResults = [...research1, ...research2];\nconst seen = new Set();\nconst uniqueResults = allResults.filter(r => {\n  if (!r || !r.url || seen.has(r.url)) return false;\n  seen.add(r.url);\n  return true;\n});\n\n// ---- Extract Authoritative External Sources ----\nconst authoritativeDomains = [\n  'gov.uk', 'hmrc.gov.uk', 'companieshouse.gov.uk', \n  'icaew.com', 'aat.org.uk', 'acca.com'\n];\n\nconst externalLinks = uniqueResults\n  .filter(r => authoritativeDomains.some(d => r.url.includes(d)))\n  .slice(0, 5)\n  .map(r => ({\n    url: r.url,\n    title: r.title || 'Official UK Resource',\n    anchor: (r.title || '').substring(0, 60)\n  }));\n\n// ---- Build Research Summary ----\nconst topSources = uniqueResults.slice(0, 8).map((r, i) => {\n  return `SOURCE ${i+1}: ${r.title || 'Unknown'}\\nURL: ${r.url}\\n${(r.content || r.description || '').substring(0, 500)}`;\n}).join('\\n\\n---\\n\\n');\n\nconst researchSummary = uniqueResults.slice(0, 6)\n  .map(r => (r.content || r.description || '').substring(0, 400))\n  .join('\\n\\n');\n\n// ---- Tax Year Calculation ----\nconst now = new Date();\nconst taxYear = now.getMonth() >= 3 \n  ? `${now.getFullYear()}/${(now.getFullYear()+1).toString().slice(2)}`\n  : `${now.getFullYear()-1}/${now.getFullYear().toString().slice(2)}`;\n\nreturn [{\n  json: {\n    topic: topic,\n    category: category,\n    wordCount: wordCount,\n    tone: tone,\n    taxYear: taxYear,\n    currentYear: now.getFullYear().toString(),\n    researchSummary: researchSummary.substring(0, 5000),\n    topSources: topSources.substring(0, 4000),\n    internalLinks: internalPages,\n    externalLinks: externalLinks,\n    sourceCount: uniqueResults.length\n  }\n}];"
      },
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        304,
        208
      ],
      "id": "fdec74e6-b3c6-4476-8fea-3db828bae3d2",
      "name": "Link Intelligence Engine"
    },
    {
      "parameters": {
        "promptType": "define",
        "text": "=You are a world-class SEO content strategist and UK tax specialist writing for directassistaccountants.co.uk.\n\n=== RESEARCH DATA ===\n{{ $json.researchSummary }}\n\n=== AUTHORITATIVE SOURCES ===\n{{ $json.topSources }}\n\n=== INTERNAL LINKING OPPORTUNITIES ===\nRelevant pages on our site:\n{{ $json.internalLinks.join('\\n') }}\n\n=== EXTERNAL LINKING OPPORTUNITIES ===\nAuthoritative UK sources:\n{{ JSON.stringify($json.externalLinks, null, 2) }}\n\n=== YOUR MISSION ===\nWrite a {{ $json.wordCount }}-word SEO-optimised blog post on: \"{{ $json.topic }}\"\nCategory: {{ $json.category }} | Tone: {{ $json.tone }} | Tax Year: {{ $json.taxYear }}\n\n=== CRITICAL SEO REQUIREMENTS ===\n\n **PRIMARY KEYWORD OPTIMIZATION** \n- Derive the BEST primary keyword from the topic (2-4 words)\n- Include in: H1 title, first 100 words, 2+ H2 headings, meta description\n- Target keyword density: 1.0-1.5%\n- Use LSI keywords naturally: synonyms, related terms, semantic variations\n\n **METADATA PERFECTION** \n- Meta title: Under 60 chars, includes primary keyword + brand\n- Meta description: 150-160 chars, includes keyword + CTA\n- Slug: lowercase-with-hyphens, no stop words, under 60 chars\n- Focus keyword: single best phrase to rank for\n\n **LINK STRATEGY (MANDATORY)** \n\n1. **Internal Links (3-5 required)** \n   - Use the provided internal URLs from our sitemap\n   - Insert naturally with contextual anchor text\n   - Example: \"Learn more about <a href=\"URL\">VAT registration</a>\"\n   - Distribute throughout the article (not clustered)\n\n2. **External Links (2-3 required)** \n   - MUST link to authoritative sources provided above\n   - Prioritize HMRC, GOV.UK, Companies House URLs\n   - Use descriptive anchor text: \"According to <a href=\"URL\" rel=\"noopener\" target=\"_blank\">HMRC guidance</a>\"\n   - Open in new tabs (target=\"_blank\")\n\n **CONTENT STRUCTURE** \n1. H2: Introduction (3 paragraphs — hook, context, preview)\n2. H2: 4-6 main sections (keyword-rich headings)\n3. H3: Sub-sections under each main section\n4. H2: Practical Tips (numbered list, 5-7 actionable steps)\n5. H2: FAQs (exactly 5 questions with 80-120 word answers)\n6. H2: Conclusion (2 paragraphs + strong CTA)\n\n **CONTENT QUALITY STANDARDS** \n- British English ONLY: organisation, analyse, programme, licence (noun)\n- Reference real UK figures: tax rates, thresholds, deadlines from {{ $json.taxYear }}\n- Cite HMRC/GOV.UK data with inline citations\n- Include 1 comparison table (HTML <table>)\n- Use bullet lists (<ul>) and numbered lists (<ol>)\n- Target Flesch reading score: 60-70 (conversational but professional)\n- E-E-A-T signals: mention Direct Assist Accountants' expertise\n\n **HTML FORMATTING (STRICT)** \n- H2 for main headings, H3 for sub-headings\n- ALL text in <p> tags\n- <strong> for important terms (sparingly)\n- <table> with <thead>, <tbody>, <th>, <td>\n- FAQ structure:\n  ```html\n  <div class=\"faq-item\">\n    <h3 class=\"faq-question\">Q: Question here?</h3>\n    <div class=\"faq-answer\"><p>Answer here.</p></div>\n  </div>\n  ```\n- NO markdown symbols (**, ##, _)\n- NO H1 in content (WordPress adds it)\n\n=== CATEGORY MAPPING ===\nAccountants=38, Bookkeeping=37, Bookkeeping Services=28, Corporation Tax=34, Self Assessment Tax=35, Tax=1, VAT=36\n\nReturn category ID for: {{ $json.category }}\n\n=== OUTPUT FORMAT ===\nReturn ONLY valid JSON (no markdown fences):\n\n{\n  \"title\": \"<60 chars with keyword>\",\n  \"content\": \"<full HTML with links>\",\n  \"slug\": \"<url-slug>\",\n  \"meta_title\": \"<60 chars>\",\n  \"meta_description\": \"<150-160 chars with CTA>\",\n  \"focus_keyword\": \"<primary keyword>\",\n  \"secondary_keywords\": \"<comma-separated LSI keywords>\",\n  \"internal_links_used\": [\"url1\", \"url2\"],\n  \"external_links_used\": [\"url1\", \"url2\"],\n  \"readability_score\": <estimated Flesch score>,\n  \"word_count\": <actual count>,\n  \"image_metadata_title\": \"<descriptive title>\",\n  \"image_metadata_slug\": \"<image-slug>\",\n  \"image_metadata_altext\": \"<keyword-rich alt under 125 chars>\",\n  \"image_metadata_caption\": \"<caption>\",\n  \"image_metadata_description\": \"<1-2 sentences>\",\n  \"category\": <numeric ID>,\n  \n}",
        "hasOutputParser": true,
        "options": {
          "systemMessage": "You are an expert SEO content writer. Always follow British English conventions and UK tax law. Prioritize E-E-A-T signals and user experience."
        }
      },
      "type": "@n8n/n8n-nodes-langchain.agent",
      "typeVersion": 3.1,
      "position": [
        608,
        208
      ],
      "id": "d059f67c-cb72-4705-930c-333ba96b497e",
      "name": "AI SEO Content Generator"
    },
    {
      "parameters": {
        "model": "openai/gpt-oss-120b",
        "options": {
          "temperature": 0.7
        }
      },
      "type": "@n8n/n8n-nodes-langchain.lmChatGroq",
      "typeVersion": 1,
      "position": [
        608,
        400
      ],
      "id": "54f75543-cebd-4b20-9b4a-57eeaa0beceb",
      "name": "Groq LLM",
      "credentials": {
        "groqApi": {
          "id": "m6pTuICPztPbd8xJ",
          "name": "Groq account"
        }
      }
    },
    {
      "parameters": {
        "jsonSchemaExample": "{\n  \"title\": \"string\",\n  \"content\": \"string\",\n  \"slug\": \"string\",\n  \"meta_title\": \"string\",\n  \"meta_description\": \"string\",\n  \"focus_keyword\": \"string\",\n  \"secondary_keywords\": \"string\",\n  \"internal_links_used\": [\n    \"string\"\n  ],\n  \"external_links_used\": [\n    \"string\"\n  ],\n  \"readability_score\": 0,\n  \"word_count\": 0,\n  \"image_metadata_title\": \"string\",\n  \"image_metadata_slug\": \"string\",\n  \"image_metadata_altext\": \"string\",\n  \"image_metadata_caption\": \"string\",\n  \"image_metadata_description\": \"string\",\n  \"category\": 0\n}"
      },
      "type": "@n8n/n8n-nodes-langchain.outputParserStructured",
      "typeVersion": 1.3,
      "position": [
        784,
        416
      ],
      "id": "bb6abe15-a132-48ae-858f-f1b236b47421",
      "name": "Structured JSON Parser"
    },
    {
      "parameters": {
        "jsCode": "// ============================================================\n// ADVANCED SCHEMA INJECTOR + LINK VALIDATOR\n// ============================================================\n\nconst output = $input.first().json.output;\nlet content = output.content || '';\nconst title = output.title || '';\nconst faqQuestions = output.faq_questions || [];\nconst focusKeyword = output.focus_keyword || '';\nconst metaDescription = output.meta_description || '';\nconst slug = output.slug || '';\nconst siteUrl = 'https://directassistaccountants.co.uk';\n\n// ---- 1. Table of Contents ----\nconst h2Matches = [...content.matchAll(/<h2[^>]*>(.*?)<\\/h2>/gi)];\nlet tocHtml = '';\nif (h2Matches.length >= 3) {\n  const tocItems = h2Matches.map((match, i) => {\n    const headingText = match[1].replace(/<[^>]+>/g, '').trim();\n    const anchorId = `section-${i+1}`;\n    content = content.replace(match[0], `<h2 id=\"${anchorId}\">${match[1]}</h2>`);\n    return `<li><a href=\"#${anchorId}\">${headingText}</a></li>`;\n  }).join('\\n');\n  \n  tocHtml = `<div class=\"toc-box\" style=\"background:#f0f4f8;border-left:4px solid #0066cc;padding:24px;margin:32px 0;border-radius:8px;box-shadow:0 2px 8px rgba(0,0,0,0.1);\">\n<p style=\"font-weight:700;font-size:18px;margin:0 0 16px;color:#0066cc;\">📋 Table of Contents</p>\n<ol style=\"margin:0;padding-left:24px;line-height:1.8;\">${tocItems}</ol>\n</div>`;\n}\n\ncontent = content.replace(/<\\/p>/, `</p>${tocHtml}`);\n\n// ---- 2. FAQ Schema ----\nlet faqSchema = '';\nif (faqQuestions.length > 0) {\n  const faqEntities = faqQuestions.map(faq => ({\n    '@type': 'Question',\n    'name': faq.question,\n    'acceptedAnswer': {'@type': 'Answer', 'text': faq.answer}\n  }));\n\n  faqSchema = `<script type=\"application/ld+json\">${JSON.stringify({\n    '@context': 'https://schema.org',\n    '@type': 'FAQPage',\n    'mainEntity': faqEntities\n  }, null, 2)}</script>`;\n}\n\n// ---- 3. Article Schema ----\nconst articleSchema = `<script type=\"application/ld+json\">${JSON.stringify({\n  '@context': 'https://schema.org',\n  '@type': 'Article',\n  'headline': title,\n  'description': metaDescription,\n  'keywords': focusKeyword,\n  'author': {\n    '@type': 'Organization',\n    'name': 'Direct Assist Accountants',\n    'url': siteUrl\n  },\n  'publisher': {\n    '@type': 'Organization',\n    'name': 'Direct Assist Accountants',\n    'logo': {\n      '@type': 'ImageObject',\n      'url': `${siteUrl}/wp-content/uploads/logo.png`\n    }\n  },\n  'mainEntityOfPage': {'@type': 'WebPage', '@id': `${siteUrl}/${slug}/`},\n  'datePublished': new Date().toISOString(),\n  'dateModified': new Date().toISOString()\n}, null, 2)}</script>`;\n\n// ---- 4. Breadcrumb Schema ----\nconst breadcrumbSchema = `<script type=\"application/ld+json\">${JSON.stringify({\n  '@context': 'https://schema.org',\n  '@type': 'BreadcrumbList',\n  'itemListElement': [\n    {'@type': 'ListItem', 'position': 1, 'name': 'Home', 'item': siteUrl},\n    {'@type': 'ListItem', 'position': 2, 'name': 'Blog', 'item': `${siteUrl}/blog/`},\n    {'@type': 'ListItem', 'position': 3, 'name': title, 'item': `${siteUrl}/${slug}/`}\n  ]\n}, null, 2)}</script>`;\n\n// ---- 5. Inject All Schemas ----\ncontent = content + '\\n' + faqSchema + '\\n' + articleSchema + '\\n' + breadcrumbSchema;\n\n// ---- 6. Link Validation ----\nconst linkMatches = [...content.matchAll(/<a[^>]+href=\"([^\"]+)\"[^>]*>/gi)];\nconst validatedLinks = linkMatches.map(m => m[1]).filter(url => \n  url.startsWith('http') && !url.includes('example.com')\n);\n\n// ---- 7. Readability Enhancements ----\ncontent = content.replace(/\\n{3,}/g, '\\n\\n');\ncontent = content.replace(/([.!?])([A-Z])/g, '$1 $2'); // Add space after punctuation\n\nreturn [{\n  json: {\n    ...output,\n    content: content,\n    validated_links: validatedLinks,\n    schema_count: 3,\n    toc_enabled: h2Matches.length >= 3\n  }\n}];"
      },
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        912,
        208
      ],
      "id": "33a58ac5-f64a-4216-afc0-5cab8ce4fdc6",
      "name": "Schema & Link Validator"
    },
    {
      "parameters": {
        "title": "={{ $json.title }}",
        "additionalFields": {
          "content": "={{ $json.content }}",
          "slug": "={{ $json.slug }}",
          "status": "draft",
          "categories": "={{ [$json.category] }}"
        }
      },
      "type": "n8n-nodes-base.wordpress",
      "typeVersion": 1,
      "position": [
        1200,
        208
      ],
      "id": "1a42faca-10f0-47ad-b2f2-a7c69c75dcf0",
      "name": "Create WordPress Post",
      "credentials": {
        "wordpressApi": {
          "id": "UsH8B4PV1mGTyUNh",
          "name": "Wordpress account 2"
        }
      }
    },
    {
      "parameters": {
        "method": "POST",
        "url": "=https://directassistaccountants.co.uk/wp-json/wp/v2/posts/{{ $json.id }}",
        "authentication": "predefinedCredentialType",
        "nodeCredentialType": "wordpressApi",
        "sendBody": true,
        "bodyParameters": {
          "parameters": [
            {
              "name": "meta",
              "value": "={{ {\n  \"_yoast_wpseo_title\": $('AI SEO Content Generator').item.json.output.meta_title,\n  \"_yoast_wpseo_metadesc\": $('AI SEO Content Generator').item.json.output.meta_description,\n  \"_yoast_wpseo_focuskw\": $('AI SEO Content Generator').item.json.output.focus_keyword,\n  \"_yoast_wpseo_linkdex\": 75,\n  \"rank_math_title\": $('AI SEO Content Generator').item.json.output.meta_title,\n  \"rank_math_description\": $('AI SEO Content Generator').item.json.output.meta_description,\n  \"rank_math_focus_keyword\": $('AI SEO Content Generator').item.json.output.focus_keyword,\n  \"rank_math_internal_links\": $('AI SEO Content Generator').item.json.output.internal_links_used.length,\n  \"rank_math_external_links\": $('AI SEO Content Generator').item.json.output.external_links_used.length\n} }}"
            }
          ]
        },
        "options": {}
      },
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.4,
      "position": [
        1504,
        208
      ],
      "id": "9dd9ac66-5a0b-4b6a-b9d9-3371db444e73",
      "name": "Update SEO Metadata",
      "credentials": {
        "wordpressApi": {
          "id": "UsH8B4PV1mGTyUNh",
          "name": "Wordpress account 2"
        }
      }
    },
    {
      "parameters": {
        "assignments": {
          "assignments": [
            {
              "name": "model",
              "value": "flux",
              "type": "string"
            },
            {
              "name": "width",
              "value": "2528",
              "type": "string"
            },
            {
              "name": "height",
              "value": "1696",
              "type": "string"
            }
          ]
        },
        "options": {}
      },
      "type": "n8n-nodes-base.set",
      "typeVersion": 3.4,
      "position": [
        1808,
        208
      ],
      "id": "66bcca74-21ba-4aa8-8c89-f4d7e523aee8",
      "name": "Image Generation Settings"
    },
    {
      "parameters": {
        "promptType": "define",
        "text": "=Create a professional image for:\nTitle: {{ $('AI SEO Content Generator').item.json.output.title }}\nKeyword: {{ $('AI SEO Content Generator').item.json.output.focus_keyword }}\n\nStyle: Photorealistic UK business setting, modern office, natural lighting, professional accountant or business owner, British cityscape, 16:9 aspect ratio, 8K quality.",
        "options": {
          "systemMessage": "Generate corporate-style image prompts for UK accounting content. Return JSON: {\"prompt_image\": {\"prompt\": \"detailed prompt here\"}}"
        }
      },
      "type": "@n8n/n8n-nodes-langchain.agent",
      "typeVersion": 3.1,
      "position": [
        2112,
        208
      ],
      "id": "15f451d4-2083-454d-a28a-28eec9014cea",
      "name": "AI Image Prompt Generator"
    },
    {
      "parameters": {
        "model": "openai/gpt-oss-20b",
        "options": {}
      },
      "type": "@n8n/n8n-nodes-langchain.lmChatGroq",
      "typeVersion": 1,
      "position": [
        2112,
        400
      ],
      "id": "36519795-e786-4dd7-8f7c-719b03114bf0",
      "name": "Groq Image Model",
      "credentials": {
        "groqApi": {
          "id": "m6pTuICPztPbd8xJ",
          "name": "Groq account"
        }
      }
    },
    {
      "parameters": {
        "url": "=https://image.pollinations.ai/prompt/{{ encodeURIComponent($json.prompt) }}",
        "sendQuery": true,
        "specifyQuery": "json",
        "jsonQuery": "={\"width\": 2528, \"height\": 1696, \"model\": \"flux\", \"seed\": 42, \"nologo\": true}",
        "options": {
          "timeout": 60000
        }
      },
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [
        2400,
        208
      ],
      "id": "47cd37b3-c40c-485d-9aae-b90cec5c40a0",
      "name": "Generate Featured Image",
      "retryOnFail": true,
      "maxTries": 3
    },
    {
      "parameters": {
        "method": "POST",
        "url": "https://directassistaccountants.co.uk/wp-json/wp/v2/media",
        "authentication": "predefinedCredentialType",
        "nodeCredentialType": "wordpressApi",
        "sendHeaders": true,
        "headerParameters": {
          "parameters": [
            {
              "name": "content-disposition",
              "value": "=attachment; filename={{ $json.slug }}.png"
            },
            {
              "name": "content-type",
              "value": "image/png"
            }
          ]
        },
        "sendBody": true,
        "contentType": "binaryData",
        "inputDataFieldName": "data",
        "options": {}
      },
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.4,
      "position": [
        2704,
        208
      ],
      "id": "9c6d61c9-d248-463c-875a-484910a70bc9",
      "name": "Upload Featured Image",
      "credentials": {
        "wordpressApi": {
          "id": "UsH8B4PV1mGTyUNh",
          "name": "Wordpress account 2"
        }
      }
    },
    {
      "parameters": {
        "method": "POST",
        "url": "=https://directassistaccountants.co.uk/wp-json/wp/v2/media/{{ $json.id }}",
        "authentication": "predefinedCredentialType",
        "nodeCredentialType": "wordpressApi",
        "sendBody": true,
        "bodyParameters": {
          "parameters": [
            {
              "name": "title",
              "value": "={{ $('AI SEO Content Generator').item.json.output.image_metadata_title }}"
            },
            {
              "name": "slug",
              "value": "={{ $('AI SEO Content Generator').item.json.output.image_metadata_slug }}"
            },
            {
              "name": "alt_text",
              "value": "={{ $('AI SEO Content Generator').item.json.output.image_metadata_altext }}"
            },
            {
              "name": "caption",
              "value": "={{ $('AI SEO Content Generator').item.json.output.image_metadata_caption }}"
            },
            {
              "name": "description",
              "value": "={{ $('AI SEO Content Generator').item.json.output.image_metadata_description }}"
            }
          ]
        },
        "options": {}
      },
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.4,
      "position": [
        3008,
        208
      ],
      "id": "19fc1856-1ef4-4d0b-a1f2-1a376f0e9319",
      "name": "Update Image Metadata",
      "credentials": {
        "wordpressApi": {
          "id": "UsH8B4PV1mGTyUNh",
          "name": "Wordpress account 2"
        }
      }
    },
    {
      "parameters": {
        "method": "POST",
        "url": "=https://directassistaccountants.co.uk/wp-json/wp/v2/posts/{{ $('Create WordPress Post').item.json.id }}",
        "authentication": "predefinedCredentialType",
        "nodeCredentialType": "wordpressApi",
        "sendBody": true,
        "bodyParameters": {
          "parameters": [
            {
              "name": "featured_media",
              "value": "={{ $json.id }}"
            },
            {
              "name": "status",
              "value": "publish"
            }
          ]
        },
        "options": {}
      },
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.4,
      "position": [
        3312,
        208
      ],
      "id": "9fbb9bf2-7b4d-47be-a708-9e8aed7e43ff",
      "name": "Set Featured Image & Publish",
      "credentials": {
        "wordpressApi": {
          "id": "UsH8B4PV1mGTyUNh",
          "name": "Wordpress account 2"
        }
      }
    }
  ],
  "pinData": {},
  "connections": {
    "Form Trigger": {
      "main": [
        [
          {
            "node": "Fetch Sitemap (Internal Links)",
            "type": "main",
            "index": 0
          },
          {
            "node": "Research: Topic + UK Accounting",
            "type": "main",
            "index": 0
          },
          {
            "node": "Research: HMRC Official Sources",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Fetch Sitemap (Internal Links)": {
      "main": [
        [
          {
            "node": "Link Intelligence Engine",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Research: Topic + UK Accounting": {
      "main": [
        [
          {
            "node": "Link Intelligence Engine",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Research: HMRC Official Sources": {
      "main": [
        [
          {
            "node": "Link Intelligence Engine",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Link Intelligence Engine": {
      "main": [
        [
          {
            "node": "AI SEO Content Generator",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "AI SEO Content Generator": {
      "main": [
        [
          {
            "node": "Schema & Link Validator",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Groq LLM": {
      "ai_languageModel": [
        [
          {
            "node": "AI SEO Content Generator",
            "type": "ai_languageModel",
            "index": 0
          }
        ]
      ]
    },
    "Structured JSON Parser": {
      "ai_outputParser": [
        [
          {
            "node": "AI SEO Content Generator",
            "type": "ai_outputParser",
            "index": 0
          }
        ]
      ]
    },
    "Schema & Link Validator": {
      "main": [
        [
          {
            "node": "Create WordPress Post",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Create WordPress Post": {
      "main": [
        [
          {
            "node": "Update SEO Metadata",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Update SEO Metadata": {
      "main": [
        [
          {
            "node": "Image Generation Settings",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Image Generation Settings": {
      "main": [
        [
          {
            "node": "AI Image Prompt Generator",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "AI Image Prompt Generator": {
      "main": [
        [
          {
            "node": "Generate Featured Image",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Groq Image Model": {
      "ai_languageModel": [
        [
          {
            "node": "AI Image Prompt Generator",
            "type": "ai_languageModel",
            "index": 0
          }
        ]
      ]
    },
    "Generate Featured Image": {
      "main": [
        [
          {
            "node": "Upload Featured Image",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Upload Featured Image": {
      "main": [
        [
          {
            "node": "Update Image Metadata",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Update Image Metadata": {
      "main": [
        [
          {
            "node": "Set Featured Image & Publish",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  },
  "active": false,
  "settings": {
    "executionOrder": "v1",
    "binaryMode": "separate"
  },
  "versionId": "0469be93-b52d-4956-9252-4acc8a4240b7",
  "meta": {
    "instanceId": "82dfe170599b97126b915ed8d3a5b5cfe7bb5e3d4193a19399f8318c93beaac6"
  },
  "id": "tYljWZ4DQmJ62iP8",
  "tags": []
}
```

---

### <a id="📄-readme-md"></a>📄 `README.md`

**File Info:**
- **Size**: 272 B
- **Extension**: `.md`
- **Language**: `text`
- **Location**: `README.md`
- **Relative Path**: `root`
- **Created**: 2026-04-29 14:48:28 (Asia/Karachi / GMT+05:00)
- **Modified**: 2026-04-29 14:51:43 (Asia/Karachi / GMT+05:00)
- **MD5**: `8f6fcaa24ca8a3779fe527cce1846be0`
- **SHA256**: `7bc0f1edcf785ab1a7ca97b38ea8a9317cb287a4ea19018d9bd12516bc8d19a1`
- **Encoding**: ASCII

**File code content:**

````markdown

# Wordpress-Blog-Generator-Advanced
Here is the wordpress blog generator that can search website to find the most useful content and make it SEO optimized and automatically post it


## Form
![alt text](/assets/form.png)
## Workflow
![workflow](/assets/image.png)
````

---

