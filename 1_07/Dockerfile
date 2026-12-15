# Start from the ubuntu image
FROM ubuntu:24.04

# Use /usr/src/app as our workdir. The following instructions will be executed in this location.
WORKDIR /usr/src/app

# Execute a command with `/bin/sh -c` prefix.
RUN apt-get update
RUN apt-get install -y  curl

# Copy script into image.
COPY script.sh .

# When running Docker run the command wil be ./script.sh
CMD ["./script.sh"]
