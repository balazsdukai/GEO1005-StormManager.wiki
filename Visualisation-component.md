Describe the rationale behind the choice of visualisation techniques for the given scenario.

Describe in specific terms the visualisation component of the SDSS:
* visualisation elements (maps and/or charts)
* design characteristics of individual elements
* functions created for data visualisation
* other packages and functions used for data visualisation (if any)

### Rule-based event symbols

Events are differentiated in their type of damage (fire, fallen tree, collapsed building), in their state (active, resolved) and whether humans are injured in the event or not. Respectively this differentiation is reflected in the symbols as well. The state of an event displayed with alternating colours, where red indicates active or unresolved events, and and black indicates resolved events. The type of the damage is indicated with the shape of the symbol, thus each damage type has a unique symbol shape. The symbol shape should resemble the damage it depicts. At last, if there are humans injured by the event a human figure appears besides the event's symbol.

### Charts of the current wind conditions

These charts give a quick overview of the current and future wind conditions in the area. For disambiguation the date of the wind data is displayed in the top left corner.

**Wind rose chart**

This chart shows the frequency and speed of wind blowing from each direction. The longer a bar in the radial diagram is, the wind coming from that direction is more frequent. Each spoke is divided by colour into wind speed ranges. The radial length of each spoke around the circle is the percentage of time that the wind blows from that direction. The wind speed is given in km/h, while the wind directions are displayed with the compass directions.

**Wind speed over time chart**

The bar chart shows what wind speeds can be expected in the coming hours in the area. The horizontal red line marks the point of highly dangerous wind speed (hurricane) which poses a safety hazard on every unit working on the field. On the x-axis of the chart the hours are marked, on the y-axis the wind speeds in kmh are marked.

    def plotChart(self):
        """
        Adapted from Jorge Gil.
        Returns
        -------
        Draws the maplotlib figures. The wind rose plot and the wind speed bar plot.
        """
        plot_layer = uf.getLegendLayerByName(self.iface, 'wind')  # in my case it is fixed to the wind layer
        if plot_layer:
            starttime = uf.getAllFeatureValues(plot_layer, 'starttime')
            starttime = [dt.datetime.strptime(date, "%Y-%m-%d %H:%M:%S") for date in starttime]
            direction = uf.getAllFeatureValues(plot_layer, 'direction')
            speed = uf.getAllFeatureValues(plot_layer, 'speed')

            # ======================
            # From: https://github.com/phobson/python-metar/blob/master/metar/graphics.py
            # prepare and create the wind direction plot
            #     '''
            #     Plots a Wind Rose. Feed it a dataframe with 'speed'(kmh) and
            #     'direction' degrees clockwise from north (columns)
            #     '''
            self.chart_subplot_radar.cla()

            d = {'starttime': starttime, 'direction': uf.getAllFeatureValues(plot_layer, 'direction'),
                 'speed': uf.getAllFeatureValues(plot_layer, 'speed')
                 }
            dataframe = pd.DataFrame(d)
            speedcol='speed'
            dircol='direction'

            def _get_wind_counts(dataframe, maxSpeed, speedcol, dircol, factor=1):
                group = dataframe[dataframe[speedcol]*factor < maxSpeed].groupby(by=dircol)
                counts = group.size()
                return counts[counts.index != 0]

            def _convert_dir_to_left_radian(directions):
                N = directions.shape[0]
                barDir = directions * np.pi/180. - np.pi/N
                barWidth = [2 * np.pi / N]*N
                return barDir, barWidth

            def _pct_fmt(x, pos=0):
                return '%0.1f%%' % (100*x)

            # set up the axis
            self.chart_subplot_radar.xaxis.grid(True, which='major', linestyle='-', alpha='0.125', zorder=0)
            self.chart_subplot_radar.yaxis.grid(True, which='major', linestyle='-', alpha='0.125', zorder=0)
            self.chart_subplot_radar.set_theta_zero_location("N")
            self.chart_subplot_radar.set_theta_direction('clockwise')

            # speed bins and colors
            def _roundup(x):
                return int(math.ceil(x / 10.0)) * 10

            speedBins = list(sorted(set([_roundup(n) for n in speed])).__reversed__())
            norm = colors.Normalize(vmin=min(speedBins), vmax=max(speedBins)) # normalize the colors to the range of windspeed

            # number of total and zero-wind observations
            total = np.float(dataframe.shape[0])
            factor = 1
            units = 'kmh'
            # calm = np.float(dataframe[dataframe[speedcol] == 0].shape[0])/total * 100

            # loop through the speed bins
            for spd in speedBins:
                barLen = _get_wind_counts(dataframe, spd, speedcol, dircol, factor=factor)
                barLen = barLen/total
                barDir, barWidth = _convert_dir_to_left_radian(np.array(barLen.index))
                self.chart_subplot_radar.bar(barDir, barLen, width=barWidth, linewidth=0.50,
                        edgecolor=(0.25, 0.25, 0.25), color=cm.jet(norm(spd)), alpha=0.8,
                        label=r"<%d %s" % (spd, units))

            # format the plot's axes
            self.chart_subplot_radar.legend(loc='lower right', bbox_to_anchor=(1.25, -0.13), fontsize=8)
            self.chart_subplot_radar.set_xticklabels(['N', 'NE', 'E', 'SE', 'S', 'SW', 'W', 'NW'])
            self.chart_subplot_radar.xaxis.grid(True, which='major', color='k', alpha=0.5)
            self.chart_subplot_radar.yaxis.grid(True, which='major', color='k', alpha=0.5)
            self.chart_subplot_radar.yaxis.set_major_formatter(FuncFormatter(_pct_fmt))
            # self.chart_subplot_radar.text(0.05, 0.95, 'Calm Winds: %0.1f%%' % calm)
            # if calm >= 0.1:
            #   self.chart_subplot_radar.set_ylim(ymin=np.floor(calm*10)/10.)

            # ======================
            # draw windspeed bar plot
            # x = time, y = wind speed
            self.chart_subplot_bar.cla()
            # loop through the speed bins
            norm = colors.Normalize(min(speed), max(speed))
            for spd, time in zip(speed, starttime):
                self.chart_subplot_bar.bar(time, spd, width=0.03, align = 'center',
                        edgecolor=(0.25, 0.25, 0.25), color=cm.jet(norm(spd)), alpha=0.8)
            self.chart_subplot_bar.set_ylim(bottom=0, top=150)

            # dangerous windspeed
            self.chart_subplot_bar.hlines(120, xmin=min(starttime), xmax=max(starttime), colors='r')
            self.chart_subplot_bar.annotate('safety hazard', xy=(.85, .82), xycoords='axes fraction',
                            horizontalalignment='center', verticalalignment='center', color = 'r')
            self.chart_subplot_bar.annotate('[kmh]', xy=(-0, 1), xycoords='axes fraction',
                            horizontalalignment='right', verticalalignment='bottom')

            # set x-axis labels
            labels = [time.strftime('%H:%M') for time in starttime]
            self.chart_subplot_bar.set_xticks(starttime)
            self.chart_subplot_bar.set_xticklabels(labels, rotation = 'vertical')

            # # Mark the current time with a vertical line — not implemented due to differring time between
            # # datetime.datetime.now().time() and the date range used in the simulation data. It would work with
            # # real-time dataset.
            # current_time = dt.datetime.now().time()
            # self.chart_subplot_bar.vlines(current_time, ymin=0, ymax=140, linestyles = 'dotted')

        # draw all the plots
        self.chart_canvas.draw()

    # example_chart
    def clearChart(self):
        self.chart_subplot_radar.cla()
        self.chart_subplot_bar.cla()
        self.chart_canvas.draw()

    def getWindDate(self):
        """
        Returns
        -------
        String. The date part of the first timestamp in the wind data.
        """
        layer = uf.getLegendLayerByName(self.iface, 'wind')
        starttime = uf.getAllFeatureValues(layer, 'starttime')
        starttime = [dt.datetime.strptime(date, "%Y-%m-%d %H:%M:%S") for date in starttime]
        date = starttime[0].strftime('%Y-%m-%d')
        return date


