export async function loadAllScores() {
	console.log("loadAllScores():Loading scores function...");
	const results = {
		scores: [],
		summary: null,
	};

	const cached = await getStoredScoreSummary(ALL_SCORE_SUMMARY_KEY);
	console.log("loadAllScores():Cached score summary:", cached);

	try {
		if (cached?.summary && isCacheWithinMonths(cached.savedAt, 3)) {
			results.summary = cached.summary;
			results.scores = cached.scores ?? [];
	
			return results;
		}

		const scores = await fetchAllScores({ pageSize: 200 });
		const summary = computeSummary(scores);
		results.scores = scores;
		results.summary = summary;
		await saveScoreSummary(results, ALL_SCORE_SUMMARY_KEY);
		console.log("------------------------------");
		console.log("Total scores fetched:", scores.length);
		// console.log("Fetched scores data:", scores);
		// console.log("Summary:", summary);

		return results;
	} catch (error) {
		if (cached?.summary) {
			results.summary = cached.summary;
			results.scores = cached.scores ?? [];

		} 
		console.error(error);
		return results;
	}
}