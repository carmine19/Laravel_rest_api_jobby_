# Jobby, API

Backend in Laravel di Jobby, una bacheca di offerte di lavoro (settembre 2021). Il frontend è in un repository separato: [Nuxtjs_Fe_jobby](https://github.com/carmine19/Nuxtjs_Fe_jobby).

![Laravel_rest_api](https://user-images.githubusercontent.com/45883138/134007961-678d54c7-37f0-4eb6-a712-73e4a1b78bf9.jpg)

## Cosa fa

- API REST in JSON per l'elenco e il dettaglio delle offerte e degli autori.
- Ogni offerta ha titolo, descrizione, data di inizio, durata e compenso, ed è collegata al suo autore.
- Autenticazione con Laravel Jetstream e Sanctum, seeder per popolare il database di prova.

## Endpoint

| Metodo | Percorso | Risposta |
|---|---|---|
| GET | `/api/jobs` | elenco delle offerte |
| GET | `/api/job/{id}` | dettaglio di un'offerta |
| GET | `/api/author` | elenco degli autori |
| GET | `/api/author/{id}` | dettaglio di un autore |

## Stack

Laravel 8, PHP, MySQL, Jetstream, Sanctum, Inertia.js, Tailwind CSS.

## Avvio in locale

```bash
composer install
npm install && npm run dev
# crea il file .env con i dati del database
php artisan key:generate
php artisan migrate --seed
php artisan serve
```
