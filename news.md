---
layout: default
title:  Nimesh's News
permalink: /news/
---

<style>
  td {
    vertical-align: top;
  }
  /* Each item is a <details>: click the title to expand it. The newest starts open. */
  .news-item {
    margin: 0;
    padding: 0;
    border: none;
    background: none;
  }
  .news-item summary {
    list-style: none;
    cursor: pointer;
    color: var(--accent);
    font-weight: normal;
    margin: 0;
    padding: 0;
    word-break: normal; /* simple.css breaks summaries mid-word */
  }
  .news-item summary::-webkit-details-marker {
    display: none;
  }
  .news-item summary::before {
    content: "+";
    display: inline-block;
    width: 1.1em;
    font-family: var(--mono-font, monospace);
    color: var(--text-light);
  }
  .news-item[open] summary::before {
    content: "\2212";
  }
  .news-item summary:hover {
    color: var(--accent-hover);
  }
  .news-item[open] summary {
    font-weight: bold;
    color: var(--text);
    margin-bottom: 0.5rem;
  }
  .news-item .news-body {
    padding-left: 1.1em;
  }
  .news-item .news-body > :last-child {
    margin-bottom: 0.5rem;
  }
  /* Phones: put the date above the item instead of in a column beside it */
  @media (max-width: 600px) {
    .news-table,
    .news-table tbody,
    .news-table tr,
    .news-table td {
      display: block;
      width: auto;
    }
    .news-table tr {
      padding: 0.6rem 0;
      border-bottom: 1px solid var(--border);
    }
    .news-table td {
      border: none;
      padding: 0;
    }
    .news-table .empty-column {
      display: none;
    }
    .news-table .date-column {
      font-size: 0.85rem;
      color: var(--text-light);
    }
  }
</style>

<table class="news-table">
  {%- assign sorted_news = site.news | sort: 'date' | reverse -%}
  {%- for item in sorted_news -%}
    <tr>
      <td class="date-column">
        {{ item.date | date: "%Y-%m-%d" }}
      </td>
      <td class="empty-column"></td>
      <td class="content-column">
        <details class="news-item"{% if forloop.first %} open{% endif %}>
          <summary>{{ item.title | escape }}</summary>
          <div class="news-body">{{ item.content }}</div>
        </details>
      </td>
    </tr>
  {%- endfor -%}
</table>

<!-- The funny archive line -->
<p class="archive-note">
  Looking for older archives? 
  The past isn't free, folks. 
  Send some cash to unlock the premium history tier.
</p>
