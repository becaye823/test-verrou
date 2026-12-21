(function () {
  // === RÉGLAGES ===
  var URL_LISTE = "https://becaye823.github.io/test-verrou/licences.txt";
  var DELAI_MAX_MS = 15000;
  // ================

  // 1. On masque la page tout de suite, le temps de vérifier
  var masque = document.createElement("style");
  masque.id = "verrou-masque";
  masque.textContent = "html{visibility:hidden !important;}";
  document.head.appendChild(masque);

  // 2. Écran affiché si le site n'est pas autorisé
  function bloquer(raison) {
    document.open();
    document.write(
      '<!DOCTYPE html><html><head><meta charset="utf-8"><title>Accès suspendu</title></head>' +
      '<body style="margin:0;height:100vh;display:flex;align-items:center;justify-content:center;' +
      'background:#0f172a;color:#f8fafc;font-family:system-ui,sans-serif;text-align:center;">' +
      '<div><h1>🔒 Licence invalide ou suspendue</h1>' +
      '<p style="color:#94a3b8;">' + raison + '</p></div></body></html>'
    );
    document.close();
  }

  // 3. Transforme une ligne de la liste en "adresse de site" (sans chemin)
  function origine(texte) {
    var t = String(texte).trim();
    if (!/^https?:\/\//i.test(t)) t = "https://" + t;
    try {
      return new URL(t).origin.toLowerCase();
    } catch (e) {
      return null;
    }
  }

  // 4. Lecture de la liste et décision
  var ctrl = new AbortController();
  var minuteur = setTimeout(function () { ctrl.abort(); }, DELAI_MAX_MS);

  fetch(URL_LISTE + "?t=" + Date.now(), { cache: "no-store", signal: ctrl.signal })
    .then(function (rep) {
      clearTimeout(minuteur);
      if (!rep.ok) throw new Error("http " + rep.status);
      return rep.text();
    })
    .then(function (texte) {
      var autorises = texte
        .split(/\r?\n/)
        .map(function (ligne) { return ligne.trim(); })
        .filter(function (ligne) { return ligne && ligne.charAt(0) !== "#"; })
        .map(origine)
        .filter(Boolean);

      if (autorises.indexOf(window.location.origin.toLowerCase()) === -1) {
        bloquer("Ce site n'est pas autorisé à utiliser cette page.");
        return;
      }

      var m = document.getElementById("verrou-masque");
      if (m) m.remove();
    })
    .catch(function () {
      bloquer("Impossible de vérifier la licence. Réessayez dans un instant.");
    });
})();
