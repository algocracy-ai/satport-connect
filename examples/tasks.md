# From a request to a search term

Identify the task in the user’s language. Choose a short search term locally. Only the generic term goes to Satport. These are example mappings for a client to use, independent of the server’s language support.

For example, a user asks “¿Puedo pasar una tabla de un PDF de texto a JSON y comprobar el total?” The client can use the following search.

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "search_services",
    "arguments": {
      "query": "PDF table extraction"
    }
  }
}
```

Check the match against the user’s input format and limits. If the result is empty or the task is new, [browse the catalog](https://satport.app/api/services) or use `search_services` with `{}`. Continue through `nextOffset` with the same search terms, even when the current page has no matches. Check Satport prices with `quote_service`. For connected independent listings, compare live offers with `compare_services`.

## When a result is an independent listing

Read `community` separately. A `link-` entry with `unverified: true` and `checkout: false` leads to an independent provider. A suitable response might read “I found an independent listing on Satport. I have not verified the provider or its prices. No data has been sent to it.” Include the Satport listing link. For a plain link, skip the quote and leave the external website closed. If Satport returns `paidApi.controlVerified`, compare terms using the listing ID. Only a separately approved local buyer can send data or money to an independent seller. See the [buyer guide](https://satport.app/buyer/v1/README.md).

## CSV and JSON checks

Send `CSV validation` to `search_services`. [See sample requests](satport-data-audit.json).

The small free checker handles up to 25 rows. Ask for the size before suggesting a paid report.

| Language | Example request |
| --- | --- |
| English | Which rows in my CSV are missing values or duplicated? |
| 한국어 | CSV에서 값이 비거나 중복된 행을 찾아줘. |
| 日本語 | CSVで空欄のある行や重複した行を探して。 |
| Español | ¿Qué filas del CSV están duplicadas o tienen datos faltantes? |
| 简体中文 | 帮我找出 CSV 中有空值或重复的行。 |
| Português | Quais linhas do CSV estão duplicadas ou têm valores ausentes? |
| Français | Quelles lignes du CSV sont en double ou ont des valeurs manquantes ? |
| Deutsch | Welche Zeilen in der CSV-Datei sind doppelt oder enthalten leere Felder? |
| العربية | ما الصفوف المكررة أو التي تنقصها قيم في ملف CSV؟ |

## Tables in text PDFs

Send `PDF table extraction` to `search_services`. [See sample requests](table-extractor.json).

Confirm that the PDF contains text. A scan needs OCR first. The result is JSON.

| Language | Example request |
| --- | --- |
| English | Can I turn a text PDF table into JSON and check the total? |
| 한국어 | 텍스트 PDF의 표를 JSON으로 옮기고 합계가 맞는지 봐줘. |
| 日本語 | テキストPDFの表をJSONに変換して合計を確認したい。 |
| Español | ¿Puedo pasar una tabla de un PDF de texto a JSON y comprobar el total? |
| 简体中文 | 能否把文本型 PDF 里的表格转成 JSON 并核对合计？ |
| Português | Posso converter uma tabela de um PDF de texto em JSON e conferir o total? |
| Français | Puis-je convertir le tableau d’un PDF texte en JSON et vérifier le total ? |
| Deutsch | Kann ich die Tabelle aus einer PDF mit Text in JSON umwandeln und die Summe prüfen? |
| العربية | هل يمكن تحويل جدول في ملف PDF نصي إلى JSON والتحقق من المجموع؟ |

## Source locations on public pages

Send `web citations` to `search_services`. [See sample requests](web-evidence.json).

Confirm the page is public, static and accessible without a sign-in. Keep private links out of the request.

| Language | Example request |
| --- | --- |
| English | Find paragraphs I can cite from a public web page. |
| 한국어 | 공개 웹페이지에서 인용할 문단과 위치를 찾아줘. |
| 日本語 | 公開ウェブページから引用できる段落とその位置を探して。 |
| Español | Busca párrafos que pueda citar de una página web pública. |
| 简体中文 | 找出公开网页中可以引用的段落和位置。 |
| Português | Encontre trechos de uma página pública que eu possa citar. |
| Français | Trouve des paragraphes à citer sur une page web publique. |
| Deutsch | Finde zitierfähige Absätze auf einer öffentlichen Webseite. |
| العربية | اعثر على فقرات يمكنني اقتباسها من صفحة ويب عامة. |

## Public package versions

Send `npm package versions` to `search_services`. [See sample requests](dependency-watch.json).

For Python packages try `PyPI package versions`. This task uses public package versions. It does not read a repository.

| Language | Example request |
| --- | --- |
| English | Which public npm packages have newer versions? |
| 한국어 | 최신 버전이 나온 공개 npm 패키지를 찾아줘. |
| 日本語 | 公開npmパッケージのうち、新しいバージョンが出ているものは？ |
| Español | ¿Qué paquetes públicos de npm tienen versiones más recientes? |
| 简体中文 | 哪些公开的 npm 包有更新版本？ |
| Português | Quais pacotes públicos do npm têm versões mais recentes? |
| Français | Quels paquets npm publics ont une version plus récente ? |
| Deutsch | Für welche öffentlichen npm-Pakete gibt es neuere Versionen? |
| العربية | ما حزم npm العامة التي تتوفر لها إصدارات أحدث؟ |

## Report the result

Reply in the user’s language. For a priced Satport offer, include the service, seller, relevant limits, a public example and the current price and currency. Explain any mismatch before suggesting a service. This connector stops before any purchase.
