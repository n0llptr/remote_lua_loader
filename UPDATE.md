### update your existing save data via n0llptr's savemounter 

Before proceeding, make sure to read the [README.md](https://github.com/n0llptr/Playstation-5-Save-Mounter/blob/main/README.md) on the PlayStation 5 Save Mounter repository.

**Important:** Make sure you have a backup of your existing savedata before modifying anything.

0. If you jailbreak using one of the Artemis/Lua games, exit the game after the exploit has successfully run.
   - Follow the remaining steps from the home menu, with no games running on your console.

1. Load an FTP server on your PS5.

2. Run the Save Mounter and enter your console's IP address.
   - You should see `Status: Connected` at the bottom of the Save Mounter.

3. Click **Setup** and wait until you see `Status: Setup Done`. Then select your user from the dropdown menu.

4. Click **Get Games** and wait until you see `Status: Refreshed Games`. Select your game from the dropdown menu.

5. Click **Search** and wait for the available save directories to appear.

6. Select the save you want to modify and click **Mount**.

7. Open your FTP client and connect to your console. Port `2121` if using [ftpsrv](https://github.com/ps5-payload-dev/ftpsrv/releases/latest).

8. Navigate to `/mnt/pfs/` and locate the mounted savedata directory.

9. Before making any modifications, create a backup of the existing savedata.
    - You can now replace the files you want to update with the corresponding files from your new savedata.
    - **WARNING:** Never delete, replace, or modify the `sce_sys` directory. Doing so can corrupt your save.
    - Avoid deleting unrelated files or directories unless you know they are not required.

10. Once you've finished modifying the save data, return to Save Mounter and click **Unmount**.
    - Wait until you see `Status: Save Unmounted`.
    - **IMPORTANT:** Never launch the game while its save is still mounted. Doing so can corrupt the save.

11. Once the save has been successfully unmounted, you can launch your game and check whether the updated save data works.

### Update your existing savedata via Garlic SaveMgr

Before proceeding, make sure to read the [README.md](https://github.com/earthonion/garlic-savemgr/blob/main/README.md) on the Garlic SaveMgr repository.

**Important:** Make sure you have a backup of your existing savedata before modifying anything.

0. Jailbreak your PS5 and load [elfldr](https://github.com/ps5-payload-dev/elfldr) on your console.

1. Download the latest `garlic-savemgr.elf` from the [Garlic SaveMgr Releases](https://github.com/earthonion/garlic-savemgr/releases/latest).

2. Send `garlic-savemgr.elf` to elfldr(9021).

3. On your PC, open a web browser and navigate to:

   `http://<ps5-ip>:8082`

   Replace `<ps5-ip>` with your console's IP address.

4. Open the **Browse** tab and locate the save you want to modify.

> Note: Before making any modifications, get a backup of your existing savedata.

5. Drag and drop the files from your updated savedata into the Browse tab to add or replace the corresponding files.

6. Once you've finished modifying the save, make sure the changes have been successfully applied before leaving the interface.

