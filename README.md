# Stackfusion Assignment — Parking Management System

## Approach
Reviewed all three services (Django, Go, Next.js), identified intentional bugs, and fixed them one by one without rebuilding the system from scratch. Kept all fixes minimal and production-reasonable.

---

## Fixes Implemented

### Django (`backend-django`)

**1. Wrong filter in available slots endpoint (`views.py`)**
- Bug: `is_occupied=True` was returning occupied slots instead of available ones
- Fix: Changed to `is_occupied=False`

**2. Slot not marked as occupied on booking (`views.py`)**
- Bug: After creating a booking, the slot's `is_occupied` field was never updated
- Fix: Added `booking.slot.is_occupied = True` and `booking.slot.save()` after booking creation

**3. Serializer depth caused booking creation to fail (`serializers.py`)**
- Bug: `depth = 1` made all related fields read-only, so POST requests with `vehicle` and `slot` IDs were rejected
- Fix: Removed `depth = 1`, added explicit `read_only=True` nested serializers (`vehicle_detail`, `slot_detail`), and added `read_only_fields = ["start_time", "end_time"]`

**4. CORS not configured (`settings.py`)**
- Bug: Frontend at port 3000 could not talk to Django at port 8000 due to missing CORS headers
- Fix: Installed `django-cors-headers`, added to `INSTALLED_APPS` and `MIDDLEWARE`, set `CORS_ALLOW_ALL_ORIGINS = True`

---

### Go (`backend-go`)

**5. Wrong SQL column name (`main.go`)**
- Bug: `JOIN parking_slot s ON b.slot_id = s.slot_id` — column `slot_id` does not exist
- Fix: Changed to `JOIN parking_slot s ON b.slot_id = s.id`

**6. Wrong WHERE condition for active bookings (`main.go`)**
- Bug: `WHERE b.end_time IS NOT NULL` returned completed bookings instead of active ones
- Fix: Changed to `WHERE b.end_time IS NULL`

---

### Next.js (`frontend-nextjs`)

**7. Wrong Django port in API config (`lib/api.js`)**
- Bug: `API_DJANGO_BASE` was pointing to port `8001` instead of `8000`
- Fix: Changed to `http://localhost:8000/api`

**8. Missing lot ID argument in slot fetch (`pages/index.js`)**
- Bug: `fetchAvailableSlots()` was called without passing `selectedLot`, causing `/api/lots//slots/available/` (double slash)
- Fix: Changed to `fetchAvailableSlots(selectedLot)`

**9. Slots not refreshing after booking (`components/SlotGrid.js`)**
- Bug: After a successful booking, the slot grid was not updated
- Fix: Added `await fetchSlots()` after `alert("Booking created")`

---

## Assumptions
- Used the provided sample data fixture as-is
- PostgreSQL runs via Docker Compose on default port 5432
- All three services run locally on their default ports (Django: 8000, Go: 8080, Next.js: 3000)
- `CORS_ALLOW_ALL_ORIGINS = True` is acceptable for a local development assignment

---

## How to Run

### Prerequisites
- Python 3.11+
- Go 1.22+
- Node.js 20+
- Docker Desktop

### 1. Start the Database
```bash
docker compose up -d
```

### 2. Start Django
```bash
cd backend-django
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py loaddata parking/fixtures/sample_data.json
python manage.py runserver 8000
```

### 3. Start Go
```bash
cd backend-go
go mod tidy
go run main.go
```

### 4. Start Next.js
```bash
cd frontend-nextjs
npm install
npm run dev
```

### 5. Open Browser
Go to: http://localhost:3000

---

## Tech Stack
- **Backend 1:** Django + Django REST Framework
- **Backend 2:** Go with `database/sql`
- **Frontend:** Next.js
- **Database:** PostgreSQL (via Docker)