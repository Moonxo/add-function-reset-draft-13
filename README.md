# add-function-reset-draft-13
function resetMyGarage() external override {
        delete garages[msg.sender];
    }
