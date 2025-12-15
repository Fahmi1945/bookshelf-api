# Bookshelf API

RESTful API untuk mengelola koleksi buku. Dibangun menggunakan Express.js.

## Instalasi

1. Clone repository ini
2. Install dependencies:
   ```bash
   npm install
   ```

## Menjalankan Server

**Production:**

```bash
npm run start
```

**Development (dengan nodemon):**

```bash
npm run start-dev
```

Server akan berjalan di `http://localhost:9000`

## API Endpoints

### 1. Menambahkan Buku

- **Method:** `POST`
- **URL:** `/books`
- **Body Request:**
  ```json
  {
    "name": "string",
    "year": "number",
    "author": "string",
    "summary": "string",
    "publisher": "string",
    "pageCount": "number",
    "readPage": "number",
    "reading": "boolean"
  }
  ```
- **Response Sukses (201):**
  ```json
  {
    "status": "success",
    "message": "Buku berhasil ditambahkan",
    "data": {
      "bookId": "1L7ZtDUFeGs7VlEt"
    }
  }
  ```

### 2. Menampilkan Seluruh Buku

- **Method:** `GET`
- **URL:** `/books`
- **Query Parameters (opsional):**
  - `?name=dicoding` - Filter berdasarkan nama (non-case sensitive)
  - `?reading=0` atau `?reading=1` - Filter berdasarkan status membaca
  - `?finished=0` atau `?finished=1` - Filter berdasarkan status selesai
- **Response Sukses (200):**
  ```json
  {
    "status": "success",
    "data": {
      "books": [
        {
          "id": "Qbax5Oy7L8WKf74l",
          "name": "Buku A",
          "publisher": "Dicoding Indonesia"
        }
      ]
    }
  }
  ```

### 3. Menampilkan Detail Buku

- **Method:** `GET`
- **URL:** `/books/{bookId}`
- **Response Sukses (200):**
  ```json
  {
    "status": "success",
    "data": {
      "book": {
        "id": "aWZBUW3JN_VBE-9I",
        "name": "Buku A",
        "year": 2010,
        "author": "John Doe",
        "summary": "Lorem ipsum dolor sit amet",
        "publisher": "Dicoding Indonesia",
        "pageCount": 100,
        "readPage": 25,
        "finished": false,
        "reading": false,
        "insertedAt": "2021-03-04T09:11:44.598Z",
        "updatedAt": "2021-03-04T09:11:44.598Z"
      }
    }
  }
  ```

### 4. Mengubah Data Buku

- **Method:** `PUT`
- **URL:** `/books/{bookId}`
- **Body Request:**
  ```json
  {
    "name": "string",
    "year": "number",
    "author": "string",
    "summary": "string",
    "publisher": "string",
    "pageCount": "number",
    "readPage": "number",
    "reading": "boolean"
  }
  ```
- **Response Sukses (200):**
  ```json
  {
    "status": "success",
    "message": "Buku berhasil diperbarui"
  }
  ```

### 5. Menghapus Buku

- **Method:** `DELETE`
- **URL:** `/books/{bookId}`
- **Response Sukses (200):**
  ```json
  {
    "status": "success",
    "message": "Buku berhasil dihapus"
  }
  ```

## Linting

Jalankan ESLint untuk memeriksa gaya penulisan kode:

```bash
npx eslint .
```

## Teknologi

- [Node.js](https://nodejs.org/)
- [Express.js](https://expressjs.com/)
- [nanoid](https://github.com/ai/nanoid)
- [ESLint](https://eslint.org/)

## Struktur Proyek

```
Bookshelf-API/
├── src/
│   ├── books.js      # Data storage
│   ├── handler.js    # Request handlers
│   ├── routes.js     # Route definitions
│   └── server.js     # Server entry point
├── .eslintrc.js      # ESLint configuration
├── package.json
└── README.md
```
