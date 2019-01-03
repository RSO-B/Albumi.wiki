# Mikrostoritev album.

## Opis
Mikrostoritev album ima možnost shranjevanja albumov in v kombinaciji s mikrostoritvijo katalog slik tudi slike v posameznih albumih.  

### **Za delovanje mikrostoritve je potrebna podatkovna baza:**
docker run -d --name postgres -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=postgres -p 5432:5432 postgres:10.5

## Travis ci 
Narejena je Travis Ci zvezna integracija za avtomatski "build" aplikacije in kreiranje docker slike, ki je nato objavljena na portalu Docker Hub.