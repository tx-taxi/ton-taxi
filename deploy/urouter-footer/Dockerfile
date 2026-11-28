# Footer assets only. The root Dockerfile remains the normal full build.
FROM hnovtmaezijzd4lf7lpnczef:0be6973249f2114fe9dcec4057f619fc3100f6b8
USER root
COPY frontend/src/resources/urouter-footer.js /app/public/resources/urouter-footer.js
COPY frontend/src/resources/urouter/ /app/public/resources/urouter/
COPY deploy/urouter-footer/patch.cjs /tmp/patch-urouter-footer.cjs
RUN node /tmp/patch-urouter-footer.cjs /app/public ton 22a4362d9760c10e && rm /tmp/patch-urouter-footer.cjs
USER node
