# Footer assets only. The root Dockerfile remains the normal full build.
FROM hnovtmaezijzd4lf7lpnczef:6ad6a7b179bad87810fce4bf4b6d68fc8217f4c4
USER root
COPY frontend/src/resources/urouter-footer.js /app/public/resources/urouter-footer.js
COPY frontend/src/resources/urouter/ /app/public/resources/urouter/
COPY deploy/urouter-footer/patch.cjs /tmp/patch-urouter-footer.cjs
RUN node /tmp/patch-urouter-footer.cjs /app/public ton d8c9b510f63b27b7 && rm /tmp/patch-urouter-footer.cjs
USER node
