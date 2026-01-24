# Base image
FROM python:3.10

# Set working directory
WORKDIR /app

# Install system dependencies for OpenCV & dlib
RUN apt-get update && apt-get install -y \
    build-essential \
    cmake \
    libglib2.0-0 \
    libsm6 \
    libxext6 \
    libxrender-dev \
    && rm -rf /var/lib/apt/lists/*

# Copy requirements first (Docker layer caching)
COPY app/requirements.txt /app/

# Upgrade pip & install Python dependencies
RUN pip install --upgrade pip
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY app/ /app/

# Copy required project folders
COPY templates/ /app/templates/
COPY static/ /app/static/
COPY data/ /app/data/
COPY training/ /app/training/
COPY recognition-process/ /app/recognition-process/

# Expose Flask port
EXPOSE 5000

# Run the application
CMD ["python", "app.py"]
