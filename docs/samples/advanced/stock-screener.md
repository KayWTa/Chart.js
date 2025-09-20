# Stock screener

```js chart-editor
// <block:setup:0>
const STOCKS = [
  {symbol: 'ALP', name: 'アルパイン・ロジスティクス', expectedReturn: 11.2, volatility: 7.6, dividend: 1.4, revenueGrowth: 14.8, pe: 18.6, debtToEquity: 0.42},
  {symbol: 'BST', name: 'ブライトソーラー・テック', expectedReturn: 16.1, volatility: 12.4, dividend: 0.6, revenueGrowth: 26.3, pe: 29.5, debtToEquity: 0.33},
  {symbol: 'CRN', name: 'クリアウォーター・リソーシズ', expectedReturn: 9.4, volatility: 5.8, dividend: 2.3, revenueGrowth: 11.2, pe: 21.1, debtToEquity: 0.38},
  {symbol: 'DYN', name: 'ダイナモ・ロボティクス', expectedReturn: 14.7, volatility: 9.9, dividend: 0.8, revenueGrowth: 21.5, pe: 24.8, debtToEquity: 0.47},
  {symbol: 'ECO', name: 'エコライフ・サービス', expectedReturn: 8.7, volatility: 5.1, dividend: 3.2, revenueGrowth: 9.4, pe: 17.6, debtToEquity: 0.29},
  {symbol: 'FNT', name: 'フロンティア・ネットワークス', expectedReturn: 13.2, volatility: 10.7, dividend: 1.1, revenueGrowth: 20.4, pe: 23.7, debtToEquity: 0.58},
  {symbol: 'GLB', name: 'グローバル・ブランズ', expectedReturn: 10.5, volatility: 6.8, dividend: 2.1, revenueGrowth: 10.7, pe: 19.5, debtToEquity: 0.41},
  {symbol: 'HAR', name: 'ハーバー・リテール', expectedReturn: 7.8, volatility: 4.6, dividend: 3.9, revenueGrowth: 6.1, pe: 16.8, debtToEquity: 0.24},
  {symbol: 'ION', name: 'イオン・バイオラボ', expectedReturn: 17.4, volatility: 13.6, dividend: 0.4, revenueGrowth: 28.1, pe: 31.2, debtToEquity: 0.52},
];

const PROFILE_CONFIG = {
  balanced: {
    label: 'バランス型',
    description: '収益性と安定性のバランスを重視',
    weights: {
      expectedReturn: 0.28,
      dividend: 0.22,
      growth: 0.2,
      valuation: 0.15,
      safety: 0.15,
    },
  },
  growth: {
    label: '成長重視',
    description: '高い成長率と株価上昇余地を重視',
    weights: {
      expectedReturn: 0.38,
      dividend: 0.08,
      growth: 0.32,
      valuation: 0.12,
      safety: 0.1,
    },
  },
  income: {
    label: '配当重視',
    description: '配当とディフェンシブ性を重視',
    weights: {
      expectedReturn: 0.24,
      dividend: 0.36,
      growth: 0.15,
      valuation: 0.1,
      safety: 0.15,
    },
  },
};

const METRIC_RANGES = {
  expectedReturn: rangeFor('expectedReturn'),
  volatility: rangeFor('volatility'),
  dividend: rangeFor('dividend'),
  revenueGrowth: rangeFor('revenueGrowth'),
  pe: rangeFor('pe'),
  debtToEquity: rangeFor('debtToEquity'),
};

function rangeFor(key) {
  const values = STOCKS.map(stock => stock[key]);
  return {min: Math.min(...values), max: Math.max(...values)};
}

function normalize(value, range, invert = false) {
  if (!range || range.max === range.min) {
    return 0.5;
  }
  const ratio = (value - range.min) / (range.max - range.min);
  const clamped = Math.min(Math.max(ratio, 0), 1);
  return invert ? 1 - clamped : clamped;
}

function buildProfileData(profileKey) {
  const profile = PROFILE_CONFIG[profileKey];
  const metrics = STOCKS.map(stock => {
    const returnScore = normalize(stock.expectedReturn, METRIC_RANGES.expectedReturn);
    const dividendScore = normalize(stock.dividend, METRIC_RANGES.dividend);
    const growthScore = normalize(stock.revenueGrowth, METRIC_RANGES.revenueGrowth);
    const valuationScore = normalize(stock.pe, METRIC_RANGES.pe, true);
    const safetyScore = (
      normalize(stock.debtToEquity, METRIC_RANGES.debtToEquity, true) +
      (1 - normalize(stock.volatility, METRIC_RANGES.volatility))
    ) / 2;

    const score = (
      returnScore * profile.weights.expectedReturn +
      dividendScore * profile.weights.dividend +
      growthScore * profile.weights.growth +
      valuationScore * profile.weights.valuation +
      safetyScore * profile.weights.safety
    );

    return {
      ...stock,
      score,
      scoreLabel: (score * 100).toFixed(1),
    };
  });

  const sorted = metrics.slice().sort((a, b) => b.score - a.score);
  const topSymbols = sorted.slice(0, 3).map(item => item.symbol);
  const topSummary = sorted.slice(0, 3).map(item => `${item.symbol} (${item.scoreLabel})`);

  return {
    data: metrics.map(item => ({
      x: item.volatility,
      y: item.expectedReturn,
      r: 6 + item.score * 18,
      symbol: item.symbol,
      company: item.name,
      dividend: item.dividend,
      revenueGrowth: item.revenueGrowth,
      pe: item.pe,
      debtToEquity: item.debtToEquity,
      scoreLabel: item.scoreLabel,
    })),
    backgroundColor: metrics.map(item => topSymbols.includes(item.symbol)
      ? Utils.transparentize(Utils.CHART_COLORS.green, 0.2)
      : Utils.transparentize(Utils.CHART_COLORS.blue, 0.4)),
    borderColor: metrics.map(item => topSymbols.includes(item.symbol)
      ? Utils.CHART_COLORS.green
      : Utils.CHART_COLORS.blue),
    profile,
    topSummary,
  };
}

const initial = buildProfileData('balanced');

const data = {
  datasets: [
    {
      label: '期待リターン vs ボラティリティ',
      data: initial.data,
      backgroundColor: initial.backgroundColor,
      borderColor: initial.borderColor,
      borderWidth: 2,
      hoverBorderWidth: 3,
    },
  ],
};
// </block:setup>

// <block:actions:1>
const actions = Object.keys(PROFILE_CONFIG).map(key => ({
  name: PROFILE_CONFIG[key].label,
  handler(chart) {
    const profileData = buildProfileData(key);
    const dataset = chart.data.datasets[0];
    dataset.data = profileData.data;
    dataset.backgroundColor = profileData.backgroundColor;
    dataset.borderColor = profileData.borderColor;
    chart.options.plugins.title.text = `Quality Stock Screener (優良銘柄) - ${profileData.profile.label}`;
    chart.options.plugins.subtitle.text = [
      profileData.profile.description,
      `注目銘柄: ${profileData.topSummary.join(', ')}`,
    ];
    chart.update();
  },
}));
// </block:actions>

// <block:config:2>
const config = {
  type: 'bubble',
  data,
  options: {
    responsive: true,
    plugins: {
      legend: {
        display: false,
      },
      title: {
        display: true,
        text: `Quality Stock Screener (優良銘柄) - ${initial.profile.label}`,
      },
      subtitle: {
        display: true,
        text: [
          initial.profile.description,
          `注目銘柄: ${initial.topSummary.join(', ')}`,
        ],
      },
      tooltip: {
        callbacks: {
          title(context) {
            const raw = context[0].raw;
            return `${raw.company} (${raw.symbol})`;
          },
          label(context) {
            const raw = context.raw;
            return `期待リターン: ${raw.y.toFixed(1)}%`;
          },
          afterLabel(context) {
            const raw = context.raw;
            return [
              `ボラティリティ: ${raw.x.toFixed(1)}%`,
              `配当利回り: ${raw.dividend.toFixed(1)}%`,
              `売上成長率: ${raw.revenueGrowth.toFixed(1)}%`,
              `PER: ${raw.pe.toFixed(1)}`,
              `D/E: ${raw.debtToEquity.toFixed(2)}`,
              `総合スコア: ${raw.scoreLabel}`,
            ];
          },
        },
      },
    },
    scales: {
      x: {
        title: {
          display: true,
          text: 'ボラティリティ (リスク%)',
        },
        ticks: {
          callback: value => `${value}%`,
        },
        suggestedMin: Math.max(0, METRIC_RANGES.volatility.min - 1),
        suggestedMax: METRIC_RANGES.volatility.max + 1,
      },
      y: {
        title: {
          display: true,
          text: '期待リターン (%)',
        },
        ticks: {
          callback: value => `${value}%`,
        },
        suggestedMin: METRIC_RANGES.expectedReturn.min - 1,
        suggestedMax: METRIC_RANGES.expectedReturn.max + 1,
      },
    },
  },
};
// </block:config>

module.exports = {
  actions,
  config,
};
```

## Docs
* [Bubble](../../charts/bubble.md)
