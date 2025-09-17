FROM eclipse-mosquitto:latest

# Copy the mosquitto configuration
COPY mosquitto/config/mosquitto.conf /mosquitto/config/mosquitto.conf

# Create necessary directories
RUN mkdir -p /mosquitto/data /mosquitto/log

# Set proper permissions
RUN chown -R mosquitto:mosquitto /mosquitto/data /mosquitto/log

# Expose the MQTT port (1883) and WebSocket port (9001)
EXPOSE 1883 9001

# Start mosquitto with the custom config
CMD ["mosquitto", "-c", "/mosquitto/config/mosquitto.conf"]
