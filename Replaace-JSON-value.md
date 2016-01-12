/* replace value JSON */
/* struktur data :    
--- {nip: "111", name: "dina", phone: "0897676576", pob: "jakarta", dob: "1989-01-28"}
--- data => data json
--- data.dob => element yang mau diganti
--- format_change => value pengganti atau data baru
*/
JSON.parse(JSON.stringify(data).replace(data.dob,format_change));