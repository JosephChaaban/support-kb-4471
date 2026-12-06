<script lang="ts">
  import reports from '#lib/data/reports-4471.json';
  import notes from '#lib/data/desk-notes.json';
  import { causeOf, uniqueById, type Report } from '#lib/kb/causes';
  import { tenantOf } from '#lib/kb/locales';

  // One row per problem a ticket holds. The cause comes from causes.ts (tenant, form, channel);
  // a report the desk read as a one-day move (desk-notes.json) is its own problem, because its
  // date moved by a day instead of trading day and month.
  type Problem = 'parser' | 'hint' | 'one-day move' | 'unplaced';
  const PROBLEMS: readonly Problem[] = ['parser', 'hint', 'one-day move', 'unplaced'];

  let { ticket, tickets = {} }: { ticket: number; tickets?: Partial<Record<Problem, string>> } = $props();

  const rows = $derived(uniqueById(reports as Report[]));
  const merged = $derived(rows.filter((r) => r.mergedInto === ticket));
  const problemOf = (r: Report): Problem =>
    notes.oneDayMove.includes(r.id) ? 'one-day move' : (causeOf(r, tenantOf(r)) ?? 'unplaced');
  const groups = $derived(
    PROBLEMS.map((p) => {
      const rs = merged.filter((r) => problemOf(r) === p);
      const days = rs.map((r) => r.receivedAt.slice(0, 10)).sort();
      return { problem: p, count: rs.length, tenants: new Set(rs.map((r) => r.tenant)).size, first: days[0], last: days.at(-1) };
    }).filter((g) => g.count > 0),
  );
</script>

<p class="sum">
  <strong>{merged.length}</strong> reports merged into #{ticket} ·
  <strong>{groups.length}</strong>
  {groups.length === 1 ? 'problem' : 'problems'}
  <span class="dupes">({(reports as Report[]).length} rows in the export; a report that came twice counts once)</span>
</p>

<table>
  <thead>
    <tr><th>problem</th><th>reports</th><th>tenants</th><th>seen</th><th>ticket</th></tr>
  </thead>
  <tbody>
    {#each groups as g (g.problem)}
      <tr>
        <td><code>{g.problem}</code></td>
        <td>{g.count}</td>
        <td>{g.tenants}</td>
        <td>{g.first} → {g.last}</td>
        <td>{#if tickets[g.problem]}<a href={tickets[g.problem]}>{tickets[g.problem]?.replace(/^.*\/issues\//, 'issue #')}</a>{:else}none yet{/if}</td>
      </tr>
    {/each}
  </tbody>
</table>

<style>
  .sum { font-size: 1.1rem; }
  .dupes { color: var(--muted); font-size: 0.8em; }
</style>
