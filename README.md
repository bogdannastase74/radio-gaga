# Radio Gaga

A web application for streaming radio with real-time song metadata and community-driven song ratings.

## Features

- Real-time radio metadata fetching from CloudFront CDN
- Song rating system (upvote/downvote)
- User identity tracking using IP and UUID hashing
- SQLite database for persistent storage
- RESTful API
- Docker support for easy deployment

## Tech Stack

- **Backend**: Node.js + Express.js
- **Database**: SQLite3 (better-sqlite3)
- **HTTP Client**: Axios
- **Environment**: dotenv for configuration
- **Development**: Nodemon for hot-reloading
- **Containerization**: Docker & Docker Compose

## Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- Docker and Docker Compose (optional, for containerized deployment)

## Installation

### Local Development

1. Clone the repository:
```bash
git clone https://github.com/bogdannastase74/radio-gaga.git
cd radio-gaga
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the root directory:
```bash
PORT=3300
```

4. Start the development server:
```bash
npm run dev
```

The server will start on `http://localhost:3300`

### Docker Development

1. Build and run with Docker Compose:
```bash
docker-compose up
```

The application will be available at `http://localhost:3300`

## Usage

### Running the Server

**Development mode** (with auto-reload):
```bash
npm run dev
```

**Production mode**:
```bash
npm start
```

## API Endpoints

### GET `/`
Health check endpoint
- **Response**: `{ message: 'RadioGaga API is running', status: 'ok' }`

### GET `/api/metadata`
Fetch current radio metadata
- **Response**: JSON metadata from CloudFront

### GET `/api/ratings/:songId`
Get rating statistics for a specific song
- **Parameters**: `songId` - Song identifier
- **Response**:
```json
{
  "up": 10,
  "down": 2
}
```

### POST `/api/rate`
Submit a rating for a song
- **Body**:
```json
{
  "songId": "song-123",
  "vote": 1,
  "uuid": "user-uuid"
}
```
- **vote**: `1` for upvote, `-1` for downvote
- **Response**: `{ success: true }`

### GET `/db-test`
Test database connection
- **Response**: Database connection status

## Project Structure

```
radiogaga/
├── public/              # Static files (frontend)
├── data/                # SQLite database storage
├── database.js          # Database configuration and schema
├── server.js            # Express server and API routes
├── package.json         # Project dependencies
├── docker-compose.yml   # Docker Compose configuration
├── Dockerfile.dev       # Docker development configuration
└── .env                 # Environment variables (not tracked)
```

## Database Schema

### ratings table
- `id` - Primary key (auto-increment)
- `song_id` - Song identifier
- `user_identity` - Hashed user identity (IP + UUID)
- `vote` - Rating value (1 or -1)
- `created_at` - Timestamp
- **Unique constraint**: (song_id, user_identity)

## Environment Variables

- `PORT` - Server port (default: 3300)
- `NODE_ENV` - Environment (development/production)

## License

ISC
