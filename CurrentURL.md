var lokasi = window.location;

var pathName = lokasi.pathname.substring(0, lokasi.pathname.lastIndexOf('/') + 1);

var pathCurrent = lokasi.href.substring(0, lokasi.href.length - ((lokasi.pathname + lokasi.search + lokasi.hash).length - pathName.length));
