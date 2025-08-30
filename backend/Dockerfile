# Use an official Python runtime as a parent image
FROM python:3.11-slim

# Set the working directory in the container
WORKDIR /app

# Copy the dependencies file to the working directory
COPY requirements.txt .

# Install any needed dependencies specified in requirements.txt
# --no-cache-dir: Disables the cache, which is useful for keeping image sizes small
# -r requirements.txt: Specifies the file to install from
RUN pip install --no-cache-dir -r requirements.txt

# Copy the rest of the application's code from the host to the container
COPY . .

# Expose port 8000 to allow communication to/from server
EXPOSE 8000

# Command to run the application
# --host 0.0.0.0 makes the server accessible from outside the container
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
