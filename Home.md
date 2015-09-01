BF Falsey Boucer

function bouncer(arr) {
  // Don't show a false ID to this bouncer.
  function filtro(value) {
    return value; 
  }
  var filtered = arr.filter(filtro);
  return filtered;
}
