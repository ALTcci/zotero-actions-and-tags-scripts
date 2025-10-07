/**
 * Add tag (if pane is visible).
 * @author Zotero Community
 * @usage 
 * @link https://github.com/windingwind/zotero-actions-tags/discussions/
 * @see https://github.com/windingwind/zotero-actions-tags/discussions/
 */

// Get the active Zotero pane document
let doc = Zotero.getActiveZoteroPane().document;

// Function to click the "Add Tag" button in the active pane
function clickAddTagButtonInActivePane() {
    // Try to find and click the 'Add Tag' button in the main library view
    let activePane = doc.querySelector('vbox#zotero-pane.deck-selected');
    if (activePane) {
        let addButton = activePane.querySelector('tags-box#zotero-editpane-tags toolbarbutton.add.section-custom-button');
        if (addButton) {
            addButton.click();
            return true;
        }
    }

    // Try to find and click the 'Add Tag' button in the PDF view
    activePane = doc.querySelector('deck#zotero-context-pane-item-deck.deck-selected');
    if (activePane) {
        let itemDetails = activePane.querySelector('item-details.zotero-item-pane-content.deck-selected');
        if (itemDetails) {
            let addButton = itemDetails.querySelector('tags-box#zotero-editpane-tags toolbarbutton.add.section-custom-button');
            if (addButton) {
                addButton.click();
                return true;
            }
        }
    }

    // No button found in either view
    return false;
}

// Execute the function
clickAddTagButtonInActivePane();