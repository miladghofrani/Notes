# Use a Python base image
FROM python:3.12-slim

# Set the working directory
WORKDIR /app

# Install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy the rest of the application
COPY . .

# Expose the port your Python app listens on (e.g., 5000 for Flask or 8000 for FastAPI)
EXPOSE 8081

# Command to run your application
CMD ["python", "app.py"]