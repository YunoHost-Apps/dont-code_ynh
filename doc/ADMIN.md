* This application installs the full Dont-code suite on YunoHost:
  * Dashboard and application host static web apps.
  * Bundled plugins (default, intl, web, finance, agenda, editor, workflow).
  * Project and data Quarkus services.
  * MongoDB databases for projects and data.
* The services are not integrated with YunoHost SSO or LDAP.
* After installation, open the app URL to access the dashboard. The dashboard and host are configured automatically for the installed domain/path.
* Optional: set a Mistral API key during install to enable AI generation features supported by project-services.
* Optional: set an SSH public key during install to allow maintenance access (restart script/sudoers as configured by the package). The app system user is added to the YunoHost `ssh.app` group when a key is defined.
* The YunoHost config panel (Apps > Dont-code > Config panel) can change both keys after installation. Updating the Mistral key rewrites the services' `.env` and reloads the project/data services; updating the SSH key rewrites `authorized_keys`, adds/removes the app system user from `ssh.app`, and enables or disables the associated restart helpers. Leave the SSH key empty to disable SSH updates.
* The system prompt used by AI application generation is deployed as `__INSTALL_DIR__/ai-app-manager.md` (i.e. `/var/www/<app_id>/ai-app-manager.md`), outside the project-services jar. You can replace this markdown file with your own instructions and restart the project service (or run the restart-services script) for the change to take effect: the prompt is read once at startup. YunoHost upgrades keep an already-replaced file.
