// Run once
if (item) return;
item = items[0];
if (!item) return '[Copy Zotero Link] item is empty';

/* Resolve bibliographic parent if needed (PDF or annotation) */
function resolveBiblioItem(selected) {
  // If regular item (bibliographic), done
  if (selected.isRegularItem && selected.isRegularItem()) return selected;
  // If attachment/annotation, prefer the parent
  if ((selected.isAttachment && selected.isAttachment()) || (selected.isAnnotation && selected.isAnnotation())) {
    if (selected.parentItem) return selected.parentItem;
  }
  return selected;
}

const biblioItem = resolveBiblioItem(item);

/* Build short author string */
function getShortAuthors(creators) {
  if (!creators || creators.length === 0) return 'Unknown';
  let authors = creators.filter(c => c.creatorType === 'author');
  if (authors.length === 0) authors = creators.filter(c => c.creatorType === 'editor');
  if (authors.length === 0) authors = creators;
  if (authors.length === 0) return 'Unknown';

  let names = [];
  for (const a of authors) {
    if (a.lastName && a.lastName.trim()) names.push(a.lastName.trim());
    else if (a.name && a.name.trim()) names.push(a.name.trim());
    else if (a.firstName && a.firstName.trim()) names.push(a.firstName.trim());
  }
  names = [...new Set(names)];
  if (names.length === 0) return 'Unknown';
  if (names.length > 2) return `${names[0]} et al.`;
  if (names.length === 2) return `${names[0]} & ${names[1]}`;
  return names[0];
}

/* Fix author artifact */
function fixTwoAuthorArtifacts(str) {
  if (!str) return str;
  let s = str.replace(/\s*&\s*/g, ' & ').replace(/\s*,\s*/g, ',');
  if (!s.includes(' & ')) return str;
  const parts = s.split(' & ');
  if (parts.length !== 2) return str;
  let left = parts[0];
  const right = parts[1];
  if (left.includes(',')) left = left.split(',')[0];
  s = `${left} & ${right}`.replace(/\s{2,}/g, ' ').trim();
  return s;
}

/* Gather metadata */
const creators = (biblioItem.getCreators ? biblioItem.getCreators() : (biblioItem.creators || []));
let authorStr = getShortAuthors(creators);
authorStr = fixTwoAuthorArtifacts(authorStr);

const date = (biblioItem.getField ? biblioItem.getField('date') : biblioItem.date) || '';
let year = '';
if (date) {
  const m = date.match(/\d{4}/);
  if (m) year = m[0];
}

/* Build zotero://select link */
const libPart = biblioItem.library.libraryType === 'user'
  ? 'library'
  : `groups/${Zotero.Libraries.get(biblioItem.libraryID).groupID}`;
const uri = `zotero://select/${libPart}/items/${biblioItem.key}`;

/* Output */
const linkText = `${authorStr}, ${year}`;
const html = `(<a href="${uri}">${linkText}</a>)`;
const fallback = `(${linkText})\n`;

const cb = new Zotero.ActionsTags.api.utils.ClipboardHelper();
cb.addText(html, 'text/html');
cb.addText(fallback, 'text/unicode');
cb.copy();

return `[Copy Zotero Link] copied (hyperlink): ${fallback.trim()}`;
