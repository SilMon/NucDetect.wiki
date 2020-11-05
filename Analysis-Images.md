After pressing the "Analyse" or "Analyse All" button on the main window, the analysis settings dialog will be opened:
![Analysis Settings Dialog](https://github.com/SilMon/NucDetect_Additional_Data/blob/main/WIKI/analysis_settings.png)
- Type: Enables either analysis via classical image processing or via machine learning
- Experiment Details: If enabled (checkbox besides the name text box), all analysed images will be assigned to the specified experiment (name, details, notes)
- Active channels: This section allows to assign specififc names to each channel. If an image channel was not used during an analysis and is thus only black, it can be deselected to decrease processing time (checkbox besides the channel name). On channel has to be selected to be the main channel, which means that the program will look for nuclei on this channel, while looking for foci on every other channel
