## [achtlv](https://achtlv.kdns.fr/c)的项目合集

 > 仅列出仍支持或维护的项目（含复刻）

### Built

- [临时短链接](https://l.achtlv.kdns.fr/)<br>游客密码：[tjy](#c)
  - [配套短链接跳转器](https://v1.mk/r)<br>短链接：[v1.mk/r](#c)

### Forked

<script>
document.addEventListener('click', e => {
  const a = e.target.closest('a[href^="#c"]');
  if (!a) return;
  e.preventDefault();
  const href = decodeURIComponent(a.getAttribute('href'));
  const text = href.startsWith('#c:') ? href.slice(3) : a.textContent;
  navigator.clipboard.writeText(text);
});
</script>