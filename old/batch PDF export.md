/**
 * Batch export PDFs from Zotero
 * @author quantumfrost00
 * @usage Configure the path to your folder in var downloadsPath = '/Users/user/Downloads'
 */

(async function () {
  var zp = Zotero.getActiveZoteroPane();

  // Use the variables provided by Actions & Tags: `items` or `item`
  var itemsFromCtx = [];
  if (typeof items !== "undefined" && items) {
    itemsFromCtx = Array.isArray(items) ? items : [items];
  } else if (typeof item !== "undefined" && item) {
    itemsFromCtx = [item];
  }

  if (!itemsFromCtx.length) {
    if (zp) zp.displayAlert(null, "No items were passed to the script. Please run this action on selected items.");
    return;
  }

  var downloadsPath = '/Users/alanspace/Downloads';
  var lockFile = Zotero.File.pathToFile(downloadsPath);
  lockFile.append('.zotero_export_lock');

  // Check if an export is already in progress
  if (lockFile.exists()) {
    if (zp) zp.displayAlert(null, "An export is already in progress. Please wait for it to complete.");
    return;
  }

  // Create lock file
  lockFile.create(Components.interfaces.nsIFile.NORMAL_FILE_TYPE, 0o666);

  try {
    var folderName = 'Zotero_Export_' + new Date().toISOString().replace(/[-:]/g, '').split('.')[0];
    var exportDir = Zotero.File.pathToFile(downloadsPath);
    exportDir.append(folderName);

    // If the folder already exists, use it instead of creating a new one
    if (!exportDir.exists()) {
      exportDir.create(Components.interfaces.nsIFile.DIRECTORY_TYPE, 0o755);
    }

    var exportCount = 0;

    for (let it of itemsFromCtx) {
      let attachments = it.getAttachments ? it.getAttachments(false) : [];
      for (let attID of attachments) {
        let att = Zotero.Items.get(attID);
        if (att && att.attachmentContentType === 'application/pdf') {
          // Support both async and sync getters
          let file = att.getFileAsync ? await att.getFileAsync() : att.getFile();
          if (file && file.exists()) {
            // Check if file already exists in export directory
            let destFile = exportDir.clone();
            destFile.append(file.leafName);
            if (!destFile.exists()) {
              file.copyTo(exportDir, file.leafName);
              exportCount++;
            }
          }
        }
      }
    }

    if (exportCount > 0) {
      if (zp) zp.displayAlert(null, `Exported ${exportCount} PDFs to ${exportDir.path}`);
    } else {
      if (zp) zp.displayAlert(null, "No new PDFs found to export.");
    }
  } finally {
    // Always remove the lock file, even if an error occurs
    if (lockFile.exists()) {
      lockFile.remove(false);
    }
  }
})();
