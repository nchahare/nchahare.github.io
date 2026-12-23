---
layout: default
title:  Nimesh's News
permalink: /news/
---

<style>
  td {
    vertical-align: top;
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
        <details class="expandable"{% if forloop.first %} open{% endif %}>
          <summary>{{ item.title | escape }}</summary>
          <div class="expandable-body">{{ item.content }}</div>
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
