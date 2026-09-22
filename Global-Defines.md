bool CvXMLLoadUtility::SetGlobalDefines()

This loads the global defines.


Forests / Mining Discovery Chances.
void CvPlot::doFeature()

Forest Regrow Formula:
Forest = 8
FEATURE_GROWTH_MODIFIER = 25

iProbability *= std::max(0, iFEATURE_GROWTH_MODIFIER + 100);
iProbability /= 100;

= 100

ROUTE_FEATURE_GROWTH_MODIFIER = -50

if (isRoute())
{
	static int const iROUTE_FEATURE_GROWTH_MODIFIER = GC.getDefineINT("ROUTE_FEATURE_GROWTH_MODIFIER");
	iProbability *= std::max(0, iROUTE_FEATURE_GROWTH_MODIFIER + 100);
	iProbability /= 100;
}

= 100 * 50
= 500 / 100 = 5

int iRoll = 100 * GC.getGame().getSpeedPercent();
Marathon = 250 * 100 = 25000

if (syncRand().get(iRoll, "CvPlot::doFeature", getX(), getY()) < iProbability) // advc.007: Log coordinates


5 / 25000 = 0.02%


int iRoll = 100 * GC.getGame().getSpeedPercent();
if (syncRand().get(iRoll, "CvPlot::doFeature", getX(), getY()) < iProbability) // advc.007: Log coordinates

Game speed for Standard = 100, Epic=150, Marathon=250

As such the chances are divided by 1,1.5 and 2.5 respectively for the game speeds.




### Mineral Discovery
void CvPlot::doImprovement()
Again, same thing, gamespeed scaling causing very low odds at higher game speeds...
